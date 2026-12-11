# ASP.NET Core MVC — Microsoft Entra ID SSO (localhost)

A generic .NET 8 MVC integration guide for an existing application with normal username/password authentication and optional Microsoft SSO per organization. All values are examples; no real organization details or credentials are included.

## Reference map — read in implementation order

This is the only guide you need to open for the SSO module. All code snippets below belong to the indicated files in your existing projects; no separate documentation files are required.

| Order | Target file / location | Reference |
|---|---|---|
| 1 | Entra MVC and API registrations | [Setup](#2-packages-and-local-development) |
| 2 | MVC/appsettings.json | [Configuration](#3-mvc-appsettingsjson) |
| 3 | MVC/Program.cs | [Authentication middleware](#4-mvc-programcs) |
| 4 | MVC/Services/IOrganizationPolicy.cs | [Organization policy](#5-organization-policy) |
| 5 | Shared/Models/MicrosoftLoginModels.cs | [Models](#6-models) |
| 6 | MVC/Controllers/AuthController.cs | [Login and callback](#7-authcontrollercs) |
| 7 | MVC/Views/Auth/Login.cshtml | [Razor view](#8-viewsauthlogincshtml) |
| 8 | API/appsettings.json, Program.cs and Controllers/MicrosoftSsoController.cs | [API authentication](#9-api-authentication-and-authorization) |
| 9 | API/Services/ApplicationLoginService.cs, repository and SQL | [Service and repository](#91-api-service-and-repository-reference) |
| 10 | Local test and deployment | [Troubleshooting](#10-troubleshooting), [Test checklist](#11-test-checklist) |

Use the namespaces of your existing MVC, API and shared model projects; add the corresponding using directives. For a separate MVC/API solution, reference the shared models project from both.

## 1. Expected behavior

| Situation | Expected behavior |
|---|---|
| SSO enabled, one eligible active Microsoft browser session | Microsoft can sign in directly |
| Multiple eligible Microsoft sessions | Microsoft can show its account picker |
| No active session | Microsoft sign-in page |
| SSO disabled for the organization | Existing username/password login only |
| Wrong tenant or unauthorized user | Deny access |

Do not set prompt=none, prompt=select_account, prompt=login, login_hint or domain_hint. Leave the default Microsoft behavior in control. The application cannot enumerate Microsoft browser sessions; account selection is not guaranteed solely by the number of accounts. MFA, consent and Conditional Access can require interaction. Use full-page same-tab redirects, not AJAX or popups.

Flow: Login page → organization policy → Microsoft challenge → /signin-oidc → MVC callback → API token and user validation → existing application login/session.

## 2. Packages and local development

MVC and API projects:

```bash
dotnet add package Microsoft.Identity.Web
dotnet dev-certs https --trust
```

Use a supported version compatible with your target framework; keep packages patched. Start the MVC app at https://localhost:7200 and the API at https://localhost:7201, or adjust all settings together.

MVC app registration: single tenant, Web platform, exact redirect URI https://localhost:7200/signin-oidc. Add a client credential and configure delegated permission to the API scope. API app registration: expose access_as_user scope; configure requestedAccessTokenVersion = 2 (in the app manifest API settings) and grant consent as required. For v2 access tokens the audience is normally the API application (client) ID; do not accept a token intended for Microsoft Graph or another API. Authorization code flow with PKCE does not require implicit ID/access token grants. Never commit actual secrets.

## 3. MVC appsettings.json

Merge this into your existing settings, not over unrelated configuration.

```json
{
  "AllowedHosts": "localhost",
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "YOUR_TENANT_ID",
    "ClientId": "YOUR_MVC_CLIENT_ID",
    "CallbackPath": "/signin-oidc"
  },
  "MicrosoftSso": {
    "Enabled": true,
    "AllowedInstance": "DEMO"
  },
  "ApplicationApi": {
    "BaseUrl": "https://localhost:7201/",
    "Scope": "api://YOUR_API_CLIENT_ID/access_as_user"
  }
}
```

```bash
dotnet user-secrets init
dotnet user-secrets set "AzureAd:ClientSecret" "YOUR_DEV_SECRET"
```

AllowedHosts is ASP.NET Core host filtering, not a corporate network check. No custom AllowedHost is required. Resolve the organization from a trusted server-side deployment/instance mapping; do not use arbitrary query parameters as authorization. For restricting access by network/device, configure approved network controls or Entra Conditional Access separately.

## 4. MVC Program.cs

Merge this into your existing authentication registration. Keep your current application cookie/default schemes; the example uses AppCookie to illustrate a separate normal-login session. Do not register an already registered cookie scheme twice.

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(o =>
{
    o.IdleTimeout = TimeSpan.FromMinutes(30);
    o.Cookie.HttpOnly = true;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
});
var scope = builder.Configuration["ApplicationApi:Scope"]
    ?? throw new InvalidOperationException("API scope missing.");

builder.Services.AddAuthentication(o =>
{
    o.DefaultScheme = "AppCookie";
    o.DefaultChallengeScheme = "AppCookie";
})
.AddCookie("AppCookie", o =>
{
    o.LoginPath = "/Auth/Login";
    o.AccessDeniedPath = "/Auth/Login";
    o.Cookie.HttpOnly = true;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
})
.AddMicrosoftIdentityWebApp(
    builder.Configuration.GetSection("AzureAd"),
    openIdConnectScheme: "Microsoft",
    cookieScheme: "MicrosoftSsoCookie")
.EnableTokenAcquisitionToCallDownstreamApi(new[] { scope })
.AddInMemoryTokenCaches();

builder.Services.PostConfigure<OpenIdConnectOptions>("Microsoft", o =>
{
    o.ResponseType = "code";
    o.UsePkce = true;
    o.Prompt = null;

    // Do not overwrite existing Microsoft.Identity.Web token events.
    var previousRemoteFailure = o.Events.OnRemoteFailure;
    o.Events.OnRemoteFailure = async context =>
    {
        if (previousRemoteFailure != null)
            await previousRemoteFailure(context);
        if (context.Result != null) return;
        context.HandleResponse();
        await context.HttpContext.SignOutAsync("MicrosoftSsoCookie");
        context.Response.Redirect(
            context.Request.PathBase.Value + "/Auth/Login?ssoError=true");
    };
});

builder.Services.Configure<CookieAuthenticationOptions>(
    "MicrosoftSsoCookie", o =>
{
    o.Cookie.Name = ".Sample.MicrosoftSSO";
    o.Cookie.HttpOnly = true;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    o.ExpireTimeSpan = TimeSpan.FromMinutes(5);
    o.SlidingExpiration = false;
});

builder.Services.AddHttpClient("ApplicationApi", client =>
{
    client.BaseAddress = new Uri(
        builder.Configuration["ApplicationApi:BaseUrl"]!);
    client.Timeout = TimeSpan.FromSeconds(30);
});

builder.Services.AddAuthorization();
// Register your existing trusted instance service here.
// Register IOrganizationPolicy with your real implementation.
// The sample below uses a fixed deployment configuration.

builder.Services.AddScoped<IOrganizationPolicy, ConfigOrganizationPolicy>();

var app = builder.Build();
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseSession();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllerRoute("default",
    "{controller=Auth}/{action=Login}/{id?}");
app.Run();
```

## 5. Organization policy

This simple sample uses a fixed deployment instance from server-side configuration. For an existing multi-instance application, replace the implementation with your trusted instance service and database policy; resolve the instance before initiating SSO and recheck the same instance in the callback.

```csharp
public sealed record OrganizationSettings(
    string Instance, bool IsMicrosoftSsoEnabled);

public interface IOrganizationPolicy
{
    Task<OrganizationSettings?> GetCurrentAsync();
}

public sealed class ConfigOrganizationPolicy(
    IConfiguration configuration) : IOrganizationPolicy
{
    public Task<OrganizationSettings?> GetCurrentAsync()
    {
        var instance = configuration["MicrosoftSso:AllowedInstance"];
        OrganizationSettings? result = string.IsNullOrWhiteSpace(instance)
            ? null
            : new OrganizationSettings(instance,
                configuration.GetValue<bool>("MicrosoftSso:Enabled"));
        return Task.FromResult(result);
    }
}
```

Optional existing organization table migration (adapt table/column names):

```sql
ALTER TABLE dbo.Organization
ADD IsMicrosoftSsoEnabled BIT NOT NULL
    CONSTRAINT DF_Organization_Sso DEFAULT (0);
```

Do not enable SSO for external instances by default. Each deployment may set MicrosoftSso:Enabled=false. If using a shared host, use a trusted host/path-to-instance mapping or other verified tenant context instead of the fixed sample policy.

## 6. Models

```csharp
public sealed record MicrosoftLoginRequest(string Instance);

public sealed class MicrosoftLoginResponse
{
    public bool Success { get; set; }
    public string? Token { get; set; }
    public ApplicationUser? User { get; set; }
}

public sealed class ApplicationUser
{
    public int UserId { get; set; }
    public string? UserName { get; set; }
    public string? EmailId { get; set; }
    public string? Mobile { get; set; }
    public int RoleId { get; set; }
    public string? BranchCode { get; set; }
    public string? Designation { get; set; }
}
```

## 7. AuthController.cs

Merge these actions into your existing controller. Existing Login GET/POST and password validation remain unchanged. Ensure your normal login and SSO use the same final application sign-in method, cookie scheme and session contract.

```csharp
using System.Security.Claims;
using System.Net.Http.Headers;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Identity.Web;

public class AuthController(
    IConfiguration configuration,
    IOrganizationPolicy organizationPolicy,
    IHttpClientFactory httpClientFactory,
    ITokenAcquisition tokenAcquisition,
    ILogger<AuthController> logger) : Controller
{
    [AllowAnonymous]
    [HttpGet]
    public async Task<IActionResult> Login(bool ssoError = false)
    {
        var settings = await organizationPolicy.GetCurrentAsync();
        ViewBag.IsMicrosoftSsoEnabled =
            settings?.IsMicrosoftSsoEnabled == true;
        if (ssoError)
            ViewBag.ErrorMessage = "Microsoft sign-in could not complete.";
        return View();
    }

    // Keep existing normal username/password POST action.

    [AllowAnonymous]
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> MicrosoftLogin()
    {
        var settings = await organizationPolicy.GetCurrentAsync();
        if (settings?.IsMicrosoftSsoEnabled != true)
            return StatusCode(403);

        await HttpContext.SignOutAsync("MicrosoftSsoCookie");

        var properties = new AuthenticationProperties
        {
            RedirectUri = Url.Action(
                nameof(MicrosoftLoginCallback), "Auth")
        };
        properties.Items["organization_instance"] = settings.Instance;

        // No prompt, no login_hint; Microsoft manages session selection.
        return Challenge(properties, "Microsoft");
    }

    [AllowAnonymous]
    [HttpGet]
    public async Task<IActionResult> MicrosoftLoginCallback()
    {
        try
        {
            var auth = await HttpContext.AuthenticateAsync(
                "MicrosoftSsoCookie");
            if (!auth.Succeeded ||
                auth.Principal?.Identity?.IsAuthenticated != true)
                return RedirectToAction(nameof(Login), new { ssoError = true });

            var settings = await organizationPolicy.GetCurrentAsync();
            string? instance = null;
            auth.Properties?.Items.TryGetValue(
                "organization_instance", out instance);

            if (settings?.IsMicrosoftSsoEnabled != true ||
                !string.Equals(instance, settings.Instance,
                    StringComparison.Ordinal))
                return StatusCode(403);

            var principal = auth.Principal;
            var tenantId = principal.GetTenantId();
            var objectId = principal.GetObjectId();

            if (string.IsNullOrWhiteSpace(objectId) ||
                string.IsNullOrWhiteSpace(tenantId) ||
                !string.Equals(tenantId, configuration["AzureAd:TenantId"],
                    StringComparison.OrdinalIgnoreCase))
                return StatusCode(403);

            var scope = configuration["ApplicationApi:Scope"]!;
            var accessToken = await tokenAcquisition.GetAccessTokenForUserAsync(
                new[] { scope },
                authenticationScheme: "Microsoft",
                user: principal);

            var client = httpClientFactory.CreateClient("ApplicationApi");
            using var request = new HttpRequestMessage(
                HttpMethod.Post, "api/auth/microsoft-login");
            request.Headers.Authorization =
                new AuthenticationHeaderValue("Bearer", accessToken);
            request.Content = JsonContent.Create(
                new MicrosoftLoginRequest(settings.Instance));

            using var response = await client.SendAsync(request);
            if (!response.IsSuccessStatusCode)
            {
                logger.LogWarning("SSO API failed: {Status}",
                    response.StatusCode);
                return RedirectToAction(nameof(Login), new { ssoError = true });
            }

            var result = await response.Content
                .ReadFromJsonAsync<MicrosoftLoginResponse>();

            if (result?.Success != true || result.User == null ||
                result.User.UserId <= 0 ||
                string.IsNullOrWhiteSpace(result.Token))
                return StatusCode(403);

            var user = result.User;

            // Replace with the same final sign-in method as normal login.
            HttpContext.Session.Clear();
            HttpContext.Session.SetString("Instance", settings.Instance);
            HttpContext.Session.SetString("UserName", user.UserName ?? "");
            HttpContext.Session.SetInt32("UserId", user.UserId);
            HttpContext.Session.SetString("EmailId", user.EmailId ?? "");
            HttpContext.Session.SetString("Mobile", user.Mobile ?? "");
            HttpContext.Session.SetInt32("RoleId", user.RoleId);
            HttpContext.Session.SetString("BranchCode", user.BranchCode ?? "");
            HttpContext.Session.SetString("Designation", user.Designation ?? "");
            HttpContext.Session.SetString("token", result.Token);

            var claims = new[]
            {
                new Claim(ClaimTypes.NameIdentifier, user.UserId.ToString()),
                new Claim(ClaimTypes.Name, user.UserName ?? ""),
                new Claim("organization_instance", settings.Instance),
                new Claim("role_id", user.RoleId.ToString())
            };

            await HttpContext.SignInAsync("AppCookie",
                new ClaimsPrincipal(new ClaimsIdentity(claims, "AppCookie")));

            return RedirectToAction("Index", "Home");
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Microsoft sign-in failed.");
            return RedirectToAction(nameof(Login), new { ssoError = true });
        }
        finally
        {
            await HttpContext.SignOutAsync("MicrosoftSsoCookie");
        }
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Logout()
    {
        HttpContext.Session.Clear();
        await HttpContext.SignOutAsync("AppCookie");
        await HttpContext.SignOutAsync("MicrosoftSsoCookie");
        return RedirectToAction(nameof(Login));
    }
}
```

Local logout intentionally does not sign the user out of Microsoft globally. A later SSO can reuse the existing Microsoft session. Protect the dashboard and business endpoints with your existing authorization policies. RoleId alone is not a substitute for permission checks.

## 8. Views/Auth/Login.cshtml

Place the Microsoft form outside the existing username/password form. A normal form navigation performs a same-tab redirect.

```cshtml
@if (ViewBag.ErrorMessage != null)
{
    <div class="alert alert-danger">@ViewBag.ErrorMessage</div>
}

@* Keep existing username/password form here. *@

@if (ViewBag.IsMicrosoftSsoEnabled == true)
{
    <form asp-controller="Auth" asp-action="MicrosoftLogin" method="post">
        @Html.AntiForgeryToken()
        <button type="submit" class="btn btn-outline-primary">
            Sign in with Microsoft
        </button>
    </form>
}
```

Enable MVC tag helpers in _ViewImports.cshtml if not already enabled:
```cshtml
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

## 9. API authentication and authorization

The API must validate the delegated Microsoft access token (not an ID token and not an email address). Configure its own app registration. The MVC client ID is checked separately from the API audience.

API appsettings.json:

```json
{
  "AllowedHosts": "localhost",
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "YOUR_TENANT_ID",
    "ClientId": "YOUR_API_CLIENT_ID"
  },
  "AllowedMvcClientId": "YOUR_MVC_CLIENT_ID"
}
```

API Program.cs additions:

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.Identity.Web;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(
        builder.Configuration.GetSection("AzureAd"));
builder.Services.AddAuthorization();
// Register your real IApplicationLoginService implementation.
// It must validate organization policy and active user membership,
// then issue the existing application's token. No fake success.

var app = builder.Build();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

If the API already has a different JWT scheme for normal application tokens, register Entra as a separate named scheme and use that scheme specifically on the Microsoft endpoint. Do not change existing business API authentication globally.

API controller (using the shared models above):

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Identity.Web;
using Microsoft.Identity.Web.Resource;

public interface IApplicationLoginService
{
    // Return null unless the organization permits Microsoft SSO,
    // the tenant/object pair maps to an active authorized user
    // in the requested organization and the app token was issued.
    Task<MicrosoftLoginResponse?> SignInMicrosoftAsync(
        string instance, string tenantId, string objectId,
        CancellationToken cancellationToken);
}

[ApiController]
[Route("api/auth")]
public class MicrosoftSsoController(
    IConfiguration configuration,
    IApplicationLoginService loginService) : ControllerBase
{
    [HttpPost("microsoft-login")]
    [Authorize(AuthenticationSchemes = JwtBearerDefaults.AuthenticationScheme)]
    [RequiredScope("access_as_user")]
    public async Task<IActionResult> MicrosoftLogin(
        [FromBody] MicrosoftLoginRequest request,
        CancellationToken cancellationToken)
    {
        var tenantId = User.GetTenantId();
        var objectId = User.GetObjectId();
        var clientId = User.FindFirst("azp")?.Value
            ?? User.FindFirst("appid")?.Value
            ?? User.FindFirst(
                "http://schemas.microsoft.com/identity/claims/appid")?.Value;

        if (string.IsNullOrWhiteSpace(tenantId) ||
            string.IsNullOrWhiteSpace(objectId) ||
            string.IsNullOrWhiteSpace(clientId) ||
            string.IsNullOrWhiteSpace(request.Instance) ||
            !string.Equals(tenantId, configuration["AzureAd:TenantId"],
                StringComparison.OrdinalIgnoreCase) ||
            !string.Equals(clientId, configuration["AllowedMvcClientId"],
                StringComparison.OrdinalIgnoreCase))
            return StatusCode(403);

        var result = await loginService.SignInMicrosoftAsync(
            request.Instance, tenantId, objectId, cancellationToken);

        if (result?.Success != true || result.User == null ||
            string.IsNullOrWhiteSpace(result.Token))
            return StatusCode(403);

        return Ok(result);
    }
}
```

Implement IApplicationLoginService using your existing user repository, organization lookup, active-status and permission checks, and token issuer. The exact database and token issuer are application-specific; do not issue a token for an unverified user. Use (instance, tid, oid) as the mapping key, not mutable email.

Example mapping schema to adapt to your own user table:

```sql
CREATE TABLE dbo.ExternalIdentityMapping
(
    InstanceCode NVARCHAR(50) NOT NULL,
    MicrosoftTenantId UNIQUEIDENTIFIER NOT NULL,
    MicrosoftObjectId UNIQUEIDENTIFIER NOT NULL,
    UserId INT NOT NULL,
    CONSTRAINT PK_ExternalIdentityMapping PRIMARY KEY
      (InstanceCode, MicrosoftTenantId, MicrosoftObjectId)
);
```

Add the appropriate foreign key to your actual organization/user tables. Provision mappings only through approved administrative workflows. Verify active membership and the SSO policy on every token exchange.

### 9.1 API service and repository reference

The controller validates the Microsoft access token. The service below adds application-level authorization before asking the existing token issuer to create an application token. It fails closed if an organization or user is not eligible.

```csharp
public sealed record AuthorizedSsoUser(
    ApplicationUser User, bool IsActive, bool IsSsoEnabled,
    bool HasApplicationAccess);

public interface IExternalIdentityRepository
{
    Task<AuthorizedSsoUser?> FindAsync(
        string instance, Guid tenantId, Guid objectId,
        CancellationToken cancellationToken);
}

public interface IApplicationTokenIssuer
{
    // Use the existing application's token issuer.
    // Bind the token to the authorized user and instance.
    Task<string?> IssueAsync(
        ApplicationUser user, string instance,
        CancellationToken cancellationToken);
}

public sealed class ApplicationLoginService(
    IExternalIdentityRepository identities,
    IApplicationTokenIssuer tokenIssuer) : IApplicationLoginService
{
    public async Task<MicrosoftLoginResponse?> SignInMicrosoftAsync(
        string instance, string tenantId, string objectId,
        CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(instance) ||
            !Guid.TryParse(tenantId, out var tenant) ||
            !Guid.TryParse(objectId, out var oid))
            return null;

        var match = await identities.FindAsync(
            instance, tenant, oid, cancellationToken);

        if (match == null || !match.IsActive || !match.IsSsoEnabled ||
            !match.HasApplicationAccess || match.User.UserId <= 0)
            return null;

        var token = await tokenIssuer.IssueAsync(
            match.User, instance, cancellationToken);

        if (string.IsNullOrWhiteSpace(token))
            return null;

        return new MicrosoftLoginResponse
        {
            Success = true,
            User = match.User,
            Token = token
        };
    }
}
```

Register the service in API Program.cs:

```csharp
builder.Services.AddScoped<IApplicationLoginService, ApplicationLoginService>();
// Also register your implementations of IExternalIdentityRepository
// and IApplicationTokenIssuer from your existing application.
```

Example parameterized SQL lookup for the repository. Adapt the illustrative Organization and ApplicationUser tables/columns to your actual schema and map the selected fields to AuthorizedSsoUser. The example assumes organization membership is represented by ApplicationUser.InstanceCode; use your real membership and permission joins if different. Do not concatenate input into SQL.

```sql
SELECT u.UserId, u.UserName, u.EmailId, u.Mobile,
       u.RoleId, u.BranchCode, u.Designation,
       u.IsActive, o.IsMicrosoftSsoEnabled,
       u.HasApplicationAccess
FROM dbo.ExternalIdentityMapping AS m
JOIN dbo.Organization AS o
  ON o.InstanceCode = m.InstanceCode
JOIN dbo.ApplicationUser AS u
  ON u.UserId = m.UserId
 AND u.InstanceCode = m.InstanceCode
WHERE m.InstanceCode = @Instance
  AND m.MicrosoftTenantId = @TenantId
  AND m.MicrosoftObjectId = @ObjectId
  AND o.IsMicrosoftSsoEnabled = 1
  AND u.IsActive = 1
  AND u.HasApplicationAccess = 1;
```

Repository parameters: @Instance (nvarchar), @TenantId (uniqueidentifier), @ObjectId (uniqueidentifier). Return null for no match; enforce uniqueness and valid foreign keys. The token issuer is intentionally an adapter to the existing application; never substitute a hard-coded token or issue an application JWT before verifying membership and access.

### 9.2 Run locally and verify

After merging the code, configuring real Entra registrations, implementing the two API adapters, and provisioning an authorized test identity, run in two terminals from the respective project directories:

```bash
# API project
dotnet restore
dotnet build
dotnet run --urls https://localhost:7201
```

```bash
# MVC project
dotnet restore
dotnet build
dotnet run --urls https://localhost:7200
```

Open https://localhost:7200/Auth/Login. Use an ordinary form submission to navigate to Microsoft; confirm the authorization request contains response_type=code and the registered redirect URI, and no forced prompt or login hint. The middleware consumes /signin-oidc and then redirects to the local MVC callback. For a disabled instance, set MicrosoftSso:Enabled=false in the MVC deployment and disable SSO in the backend organization policy; verify both the hidden button and the rejected direct endpoint.

For debugging, check the HTTP status at each boundary: initial MVC challenge (redirect), Microsoft callback (validated by middleware), API token validation (401 for missing/invalid token, typically 403 for insufficient authorization), and final application sign-in. Never log bearer tokens or secrets.

## 10. Troubleshooting

- AADSTS900971: no reply address provided. Inspect the actual authorize request in browser Network tools for redirect_uri; verify callback binding and reverse proxy behavior.
- AADSTS50011: redirect URI mismatch. Match scheme, host, port and path exactly to registration.
- AADSTS700054: id_token response type not enabled. Use response_type=code and PKCE; do not enable implicit flow merely to fix a misconfigured code-flow app.
- If a picker appears every time, remove prompt=select_account from configuration, challenge properties and redirect event overrides. Do not set prompt=none if interactive fallback is needed.
- /signin-oidc is the middleware callback. Auth/MicrosoftLoginCallback is the local post-authentication action; do not register it as a substitute.
- Log only safe diagnostic values such as redirect URI and response type. Never log authorization codes, raw tokens, credentials or state.

For debugging, inspect the final request or wrap the existing redirect event without discarding its behavior.

## 11. Test checklist

- [ ] Single eligible browser session: direct SSO when policies permit.
- [ ] Multiple eligible browser sessions: Microsoft account selection when needed.
- [ ] No eligible session: interactive sign-in.
- [ ] External instance: no SSO button; direct POST is rejected.
- [ ] Invalid tenant or missing object identifier: access denied.
- [ ] Wrong API audience, missing scope or unexpected client: rejected.
- [ ] Unregistered or inactive user: no application token/session.
- [ ] Tampered organization context: callback/API denies access.
- [ ] Local logout clears application session; Microsoft session may remain.
- [ ] MFA/consent and remote failure handled without redirect loops.

## 12. Production notes and limitations

This is an integration reference, not a tested drop-in replacement for an unknown project. The normal-login code, real instance resolution, API login service, database constraints and existing token issuer must be integrated and tested. In a multi-instance deployment use distributed session/token caches, shared protected Data Protection keys, trusted reverse-proxy forwarded headers, validated hosts and secure secret storage. Review tenant isolation, local-session lifecycle and access revocation with the application's security team. No real credentials or company details belong in a public repository.

References:
- https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow
- https://learn.microsoft.com/en-us/entra/identity-platform/scenario-web-app-sign-user-overview
- https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-verification-scope-app-roles
