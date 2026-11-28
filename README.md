# TenantHub — multi-tenant Blazor + API (.NET 11)

A multi-tenant web application built with:

- **Blazor Web App** front end (server-side rendering, cookie-based BFF session)
- **ASP.NET Core controllers** API with JWT bearer auth
- **EF Core** + **ASP.NET Core Identity** (shared database, tenant discriminator)
- **.NET 11** / C# 13

Tenant master (platform) provisions workspaces. Every workspace has its own sign-in page,
its own branding and its own administrators, who create and manage their own users. A tenant
can never read or write another tenant's users: the tenant comes from the access token, never
from a route or request body.

## Solution layout

| Project | Purpose |
| --- | --- |
| `src/MultiTenant.Domain` | Entities (`Tenant`, `AppUser`), roles, slug rules |
| `src/MultiTenant.Contracts` | DTOs / request models shared by the API and the web app |
| `src/MultiTenant.Infrastructure` | `AppDbContext` (query-filter tenancy), seeding, EF migrations |
| `src/MultiTenant.Api` | Controllers API, JWT issuing/validation, tenant-scope middleware |
| `src/MultiTenant.Web` | Blazor front end, session store, typed API client, pages |

## Run it

Requires the .NET 11 SDK. Two processes: API on `5080`, web app on `3000`.

```bash
# terminal 1 — API (applies migrations and seeds on first run)
dotnet run --project src/MultiTenant.Api

# terminal 2 — web front end
dotnet run --project src/MultiTenant.Web
```

Then open <http://localhost:3000>.

The API stores its SQLite database at `src/MultiTenant.Api/App_Data/multitenant.db` and applies
migrations on startup. Delete that folder to start from a clean seed.

### Configuration

`src/MultiTenant.Api/appsettings.Development.json` contains development-only values:

- `Jwt:SigningKey` — HMAC key, **must be replaced** outside development (`Jwt__SigningKey`)
- `Seed:PlatformAdminPassword` — password for the seeded platform administrator
- `Seed:IncludeDemoTenants` — seeds the demo workspaces below

`src/MultiTenant.Web/appsettings.json` → `Web:ApiBaseUrl` points at the API.

The API refuses to start without a signing key of at least 32 bytes, so production must supply
one through configuration, user-secrets or `Jwt__SigningKey`.

### Demo credentials (development seed)

| Sign-in | URL | E-mail | Password |
| --- | --- | --- | --- |
| Tenant master | `/login` | `admin@tenanthub.local` | `Passw0rd!123` |
| Acme admin | `/t/acme/login` | `admin@acme.test` | `Passw0rd!123` |
| Acme member | `/t/acme/login` | `member@acme.test` | `Passw0rd!123` |
| Globex admin | `/t/globex/login` | `admin@globex.test` | `Passw0rd!123` |

## Routes

| Route | Access | What it does |
| --- | --- | --- |
| `/` | public | Workspace picker (public tenant directory) |
| `/login` | public | Tenant master sign-in |
| `/t/{slug}/login` | public | Tenant-specific, branded sign-in page |
| `/t/{slug}` | tenant member | Workspace dashboard |
| `/t/{slug}/users` | tenant admin | Create users, list the team |
| `/t/{slug}/users/{id}` | tenant admin | Change role/status, reset password, delete |
| `/platform` | platform admin | All workspaces with user counts |
| `/platform/tenants/new` | platform admin | Create a workspace + its first administrator |
| `/platform/tenants/{id}` | platform admin | Edit/suspend/delete a workspace |
| `/account` | signed in | Profile and change password |
| `/logout` | signed in | Sign out (POST) |

## API

| Endpoint | Auth | Notes |
| --- | --- | --- |
| `GET /api/public/tenants` | anonymous | Active workspaces for the picker |
| `GET /api/public/tenants/{slug}` | anonymous | Branding for a sign-in page |
| `POST /api/auth/login` | anonymous, rate limited | `tenantSlug` omitted = tenant master |
| `POST /api/auth/change-password` | bearer | Returns a replacement token for the calling session |
| `GET /api/tenant/summary` | tenant member | Workspace + caller profile |
| `GET/POST /api/tenant/users`, `GET/PUT/DELETE /api/tenant/users/{id}` | tenant admin | Tenant derived from the token |
| `POST /api/tenant/users/{id}/reset-password` | tenant admin | |
| `GET/POST /api/tenants`, `GET/PUT/DELETE /api/tenants/{id}` | platform admin | Tenant master |

OpenAPI is served at `/openapi/v1.json` in Development. `GET /health` is anonymous.

## How tenancy is enforced

1. `AuthController` resolves the workspace slug, scopes the request to it and only then looks up
   the user, so the same e-mail address can exist in several workspaces.
2. Tokens carry `tenant_id`, `tenant_slug` and `role`. `TenantScopeMiddleware` copies `tenant_id`
   onto the `AppDbContext` for the request.
3. `AppUser` has a global query filter (`TenantId == CurrentTenantId`). Every tenant query is scoped
   automatically; platform endpoints opt out explicitly with `IgnoreQueryFilters()`.
4. Unique indexes are `(TenantId, NormalizedUserName)` and `(TenantId, NormalizedEmail)` instead of
   Identity's global unique user name.
5. Tenant administrators cannot demote, deactivate or delete their own account. Because every caller
   of these endpoints is an active administrator, that rule is also what keeps a workspace from
   losing its last active administrator.

## Immediate revocation

Access tokens are long-lived (120 minutes), but they are re-checked against the database on every
request (`TokenStateValidation`, wired into the JWT bearer `OnTokenValidated` event). A token stops
working on the **next request** when:

- the account is deactivated or deleted (`IsActive = false`, or the row is gone)
- the user's password is reset by an administrator, or changed by the user
- the user's role or status changes (the security stamp is bumped)
- the workspace is suspended
- the token's `tenant_id` no longer matches the account

Password changes and administrative resets bump the Identity security stamp, which is embedded in
the token as `sstamp`. `POST /api/auth/change-password` returns a fresh token so the caller's own
session stays signed in while every other token for that account is invalidated.

This costs one indexed lookup per authenticated request (plus one tenant-status lookup for tenant
tokens).

## Front end session handling

The browser never receives an API token. Sign-in stores the JWT in an in-memory
`SessionStore` and sets an `HttpOnly` cookie containing only a Data-Protection-encrypted session
id. Every request resolves the session server-side, so pages can call the API on the user's
behalf while the token stays on the server.

When the API revokes a token (deactivated account, password reset elsewhere, suspended
workspace) the next call returns `401`, and the page sends the visitor to the matching sign-in
page.

Session state is process-local. Running more than one web instance requires replacing
`SessionStore` with a distributed cache (e.g. Redis) and sharing Data Protection keys.

## Tests

```bash
dotnet test
```

`tests/MultiTenant.Api.IntegrationTests` hosts the API in-process with `WebApplicationFactory`
against a throw-away SQLite database that is created, migrated and seeded per test run and deleted
on dispose. `TokenRevocationTests` covers the immediate-revocation guarantees end to end: user
deactivation, reactivation (the old token stays dead), user deletion, workspace deletion,
administrator password reset, role change, workspace suspension, and self-service password change
with its replacement token.
`WorkspaceIsolationTests` covers the other half of the same check: a token issued in one workspace
cannot read or change another workspace's users. `PlatformBoundaryTests` pins the platform /
workspace boundary: a workspace token gets 403 on `api/tenants`, a platform token gets 403 on
`api/tenant/*`. `AdminGuardRailTests` covers the rules that keep a workspace administrable and its
keys unique: no self-demotion, self-deactivation or self-deletion (so the last active administrator
is always protected), unique workspace keys and e-mail addresses per workspace.

The login rate limit is configurable through `RateLimiting:LoginPerMinute` (default 20 per minute
per client). The tests raise it so repeated sign-ins do not trip the limiter.

## Production checklist

- Set `Jwt__SigningKey` (≥ 32 bytes) from a secret store; remove the development key.
- Set `Seed__PlatformAdminPassword` once, or seed the platform administrator out of band, then
  change the password after the first sign-in.
- Terminate TLS at the proxy and keep `UseForwardedHeaders` restricted to known proxies
  (the development configuration trusts all forwarded headers so the preview proxy works).
- Point `ConnectionStrings__Default` at SQL Server/Azure SQL, install
  `Microsoft.EntityFrameworkCore.SqlServer`, switch `UseSqlite` to `UseSqlServer` and regenerate the
  migrations for that provider.
- Replace the in-memory session store with a distributed one for multi-instance hosting.
