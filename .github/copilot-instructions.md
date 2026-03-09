# PaymentHub AI Coding Instructions

## Architecture Overview

This is a .NET 10 subscription and payment processing system with ProPay/ProtectPay integration. The system manages recurring payments through state machine-driven workflows with automated background jobs for invoice generation, payment processing, and delinquency tracking.

**Key Components:**
- **PaymentHub.Api**: Main ASP.NET Core application combining REST API and Blazor Server web UI (PostgreSQL + EF Core)
- **proPaySDK**: TypeScript SDK for ProPay SPI encryption (server-side Node.js only)
- **PaymentHub.Api.Tests**: xUnit test suite with FakeItEasy and FluentAssertions

**Architecture:**
- Single unified application at `localhost:5001` (development) or `paymentapp.example` (production)
- `/api/v1/*` routes: RESTful API endpoints (API key authentication)
- `/`, `/Account/*`, Blazor UI routes: Web portal (Identity cookie authentication)
- ProPay integration uses both server-side (API) and client-side (browser) encryption

## Blazor Web Application

### Project Structure
- **PaymentHub.Api/Components/**: Blazor Server components and pages
- **PaymentHub.Api/Components/Pages/**: Razor pages (Home, Auth, etc.)
- **PaymentHub.Api/Components/Account/**: Identity UI components
- **PaymentHub.Api/wwwroot/**: Static assets and JavaScript (ProPay encryption)
- **PaymentHub.Api/Controllers/**: API controllers (API key protected)

### Authentication Flow
The application uses **dual authentication schemes**:

**1. API Routes (`/api/*`)**: API key authentication via custom middleware
```csharp
// API client provides these headers:
// X-API-Key: {account_api_key}
// X-Account-Id: {account_id}
```

**2. Blazor UI Routes**: ASP.NET Core Identity with cookie authentication
```csharp
// Standard Identity authentication
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize]

// Access user info
@inject AuthenticationStateProvider AuthStateProvider

var authState = await AuthStateProvider.GetAuthenticationStateAsync();
var user = authState.User;
```

**Key Difference from Previous Architecture:**
- ❌ **OLD**: Separate web project making HTTP calls to the API
- ✅ **NEW**: Unified application where Blazor components directly inject services (no HTTP overhead)
- Blazor pages can inject business services: `IInvoiceService`, `IPaymentMethodService`, etc.
- No need for `IPaymentHubApiClient` - use services directly

### Payment Link System (One-Time Payee Auto-Login)

PaymentHub supports secure, one-time payment links for invoices. The system is designed so a payee can open a link and be automatically signed into the Blazor UI, then redirected to the invoice payment page.

**Flow (end-to-end)**
1. **API generates link**: Organization/admin calls `POST /api/v1/invoices/{id}/payment-link` with:
    - `userId` (must match the invoice payee)
    - `redirectUrl` (captured for auditing/future use)
2. **Token in URL**: The API returns a `paymentUrl` like `/auth/{token}`.
3. **Anonymous redemption route**: `/auth/{token}` is an anonymous Blazor route that:
    - Validates the token and enforces expiry
    - Consumes the token (single-use) so it cannot be replayed
    - Signs the payee into the Blazor UI (provisioning an Identity user if necessary)
4. **Redirect to payment**: User is redirected to the existing invoice payment UI at `/invoice/{invoiceId}/payment`.

**Security properties**
- **Hashed tokens at rest**: Only the SHA-256 hash of the token is stored in the database; the raw token never persists.
- **Single-use**: The token row is deleted on successful validation.
- **TTL**: Tokens expire 60 minutes after creation.
- **Bearer-token semantics**: Anyone with the raw link can redeem it; treat payment URLs as secrets and only deliver over trusted channels + HTTPS.

**Anonymous route**
- The payment link redemption route is `/auth/{token}` and is intentionally accessible without prior authentication.

### Service Injection Pattern
Blazor components inject services directly instead of making API calls:

```csharp
@page "/invoices"
@inject IInvoiceService InvoiceService
@inject AuthenticationStateProvider AuthStateProvider
@attribute [Authorize]

@code {
    private List<Invoice> invoices = new();

    protected override async Task OnInitializedAsync()
    {
        var authState = await AuthStateProvider.GetAuthenticationStateAsync();
        var userId = authState.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        
        // Direct service call - no HTTP
        invoices = await InvoiceService.GetInvoicesByUserIdAsync(userId);
    }
}
```

### ProPay Client-Side Encryption (PCI Compliance)
**CRITICAL:** Payment card data must NEVER be sent to PaymentHub API servers.

**Flow:**
1. Web page calls `GET /api/v1/propay/settings-cipher` to get temporary encryption token
2. User enters card/ACH data in browser form
3. JavaScript library (`wwwroot/js/propay-encryption.js`) encrypts data using Web Crypto API
4. Encrypted data is posted directly to ProPay endpoint (NOT PaymentHub API)
5. ProPay returns payment method token
6. Token is sent to PaymentHub API to link payment method to user

**JavaScript Usage:**
```javascript
// 1. Get encryption token from PaymentHub API
const response = await fetch('/api/v1/propay/settings-cipher');
const { cipher } = await response.json();

// 2. Create payment payload
const cardData = PaymentHubProPay.createCreditCardPayload({
    cardNumber: '4111111111111111',
    expirationDate: '1225', // MMYY
    cvv: '123',
    description: 'Visa ending 1111'
});

// 3. Encrypt data
const encrypted = await PaymentHubProPay.encryptPaymentData(cipher, cardData);

// 4. Submit directly to ProPay
const result = await PaymentHubProPay.submitToProPay(encrypted, cipher, payerId);

// 5. Send ProPay token to PaymentHub API
await ApiClient.PostAsync('/api/v1/payment-methods', {
    userId: userId,
    proPayToken: result.paymentMethodId
});
```

**Blazor JSInterop:**
```csharp
@inject IJSRuntime JS

private async Task AddPaymentMethod()
{
    // Get encryption token from API endpoint
    var cipherResponse = await Http.GetFromJsonAsync<ProPayCipherResponse>("/api/v1/propay/settings-cipher");

    // Call JavaScript encryption
    var encrypted = await JS.InvokeAsync<string>(
        "PaymentHubProPay.encryptPaymentData",
        cipherResponse.Cipher,
        new { /* card data */ }
    );
    
    // Submit to ProPay and handle token...
}
```

### Navigation Structure
- `/` - Home page with login link
- `/login` - Login with API key and account ID
- **Payee Portal** (individual users):
  - `/payee/invoices` - View invoices and make payments
  - `/payee/payment-methods` - Manage credit cards, ACH, HSA accounts
  - `/payee/payment-history` - View past payments
- **Organization Portal** (admin accounts):
  - `/organization/dashboard` - Analytics and metrics
  - `/organization/invoices` - Manage all invoices
  - `/organization/payments` - View payment activity
    - `/organization/templates` - Invoice template CRUD + branding
  - `/organization/users` - User management

### Component Patterns
- All protected pages check authentication in `OnInitializedAsync()`
- Redirect to `/login?returnUrl={currentUrl}` if not authenticated
- Use `@inject` directives for services (avoid constructor injection)
- Loading states: `@if (!isLoaded) { <p><em>Loading...</em></p> }`
- Error handling: Catch exceptions and display user-friendly messages

## API Architecture

### Authentication & Authorization

All API endpoints require two headers (except `/swagger`, `/hangfire`, `/api/openapi`):
- `X-API-Key`: Account API key (generated via `POST /api/accounts/{id}/api-key`)
- `X-Account-Id`: Account identifier

Access control pattern in controllers:
```csharp
// BaseController provides these methods:
var accountId = GetAccountId();           // Current authenticated account
var masterAccountId = GetMasterAccountId(); // Master account if sub-account
var isMaster = IsMasterAccount();         // Check if account is master
await CanAccessUserAsync(context, userId); // Verify account can access user
```

See ApiKeyAuthenticationMiddleware.cs in `Middleware/` for implementation.

### Master/Sub-Account Hierarchy

The system supports multi-tenant hierarchies via master accounts:

- **Master Accounts**: Super admin accounts (`IsMaster = true`) that can access and control sub-accounts
- **Sub-Accounts**: Regular accounts linked to a master account for hierarchical management
- Use `GetMasterAccountId()` to retrieve the master account for privilege checks
- Use `IsMasterAccount()` to determine if current account has master privileges

Pattern for access control:
```csharp
if (!IsMasterAccount()) {
    // Restrict access to sub-account operations
    return Forbid();
}
```

## State Machine Patterns

The codebase uses **Stateless** library for workflow management. State machines are instantiated per-entity:

**Recurring Payment States:** Draft → Active → Paused/Completed/Cancelled/Delinquent  
**Invoice States:** Draft → Pending → Paid/Failed/Overdue → Cancelled

```csharp
// Example from RecurringPaymentService:
var sm = new RecurringPaymentStateMachine(payment.Status);
if (sm.CanFire(RecurringPaymentTrigger.Activate)) {
    sm.Fire(RecurringPaymentTrigger.Activate);
    payment.Status = sm.State;
}
```

State changes are logged via `IStateChangeService`. See RecurringPaymentStateMachine.cs and InvoiceStateMachine.cs in `StateMachines/`.

## Background Jobs (Hangfire)

Jobs are scheduled in Program.cs with cron expressions and use the service locator pattern via HangfireJobHelper.cs:

- **1 AM**: Invoice creation (30 days before due)
- **2 AM**: Recurring invoice generation
- **6 AM**: Delinquency checks
- **8 AM**: Payment method expiry checks
- **9 AM**: Invoice reminders
- **10 AM**: Invoice payment processing
- **11 AM**: Past due notifications

When adding new jobs:
1. Create class in `Jobs/` with `ExecuteAsync(CancellationToken)` method
2. Register as scoped service in `Program.cs`
3. Add helper method to `HangfireJobHelper`
4. Schedule in `Program.cs` with `RecurringJob.AddOrUpdate`

## Service Layer Patterns

Services follow interface-based DI with scoped lifetimes. Key services:

- **IProPayService**: Direct ProPay API integration (see `Services/Propay/`)
- **IProtectPayService**: ProtectPay tokenization (create/delete payer accounts)
- **IPaymentMethodService**: Payment method CRUD with default selection
- **IRecurringPaymentService**: State machine-driven subscription lifecycle
- **IInvoiceService**: Invoice management with state transitions
- **IWebhookDeliveryService**: Event notification delivery
- **INotificationTrackingService**: Prevents duplicate notifications

Services use EF Core repositories directly (no separate repository pattern).

## Webhook Delivery System

Accounts provide webhook URLs to receive event notifications for invoice lifecycle events. The system sends HTTP POST requests to client systems for side-effect handling.

**Event Types:**
- `payment.success`: All invoice payments processed successfully
- `payment.failure`: All invoice payments failed
- `payment.partial_failure`: Some payments succeeded, some failed

**Implementation Pattern:**
```csharp
// Get webhook URL from account configuration
var webhookUrl = account.WebhookUrl; // TODO: Store in Account model

// Send webhook via IWebhookDeliveryService
await _webhookService.SendWebhookAsync(webhookUrl, payload, eventType);
```

Use `WebhookEventTypes` constants (see `Models/WebhookEventTypes.cs`) instead of magic strings. Current implementation in InvoicePaymentProcessingJob.cs shows webhook patterns. Account webhook URL configuration needs to be added to the Account model and exposed via API endpoints.

## HSA Payment Limits

The system enforces monthly spending limits for HSA (Health Savings Account) payments:

- **Individual Plans**: Lower monthly limit for single-person medical plans
- **Family Plans**: Higher monthly limit for family medical plans
- Limits are tracked per calendar month via `HSAPaymentLimit` model
- When creating recurring payments with HSA payment methods, validate against monthly limits
- Split payments between HSA and regular payment methods when amounts exceed HSA limits

Business rule: Always process HSA payment first, then regular payment for the remaining balance.

## Database Conventions

- **Connection String**: `NEON_CONNECTION_STRING` env var or `appsettings.json` → `ConnectionStrings:NeonConnection`
- **Migrations**: Run `dotnet ef migrations add <Name> --project PaymentHub.Api` and `dotnet ef database update --project PaymentHub.Api`
- **Navigation Properties**: Use `Include()` for related entities (EF Core does not lazy load by default)
- **DTOs**: Located in `Models/DTOs/` namespace, separate from domain models

## ProPay Integration

The system integrates with ProPay via:
1. **C# Backend**: `IProPayService` and `IProtectPayService` for API calls
2. **TypeScript SDK** (`proPaySDK/`): SPI encryption/decryption (server-side only)

**TypeScript SDK Critical Note:** Never import in client-side code. Use Next.js API routes/Server Actions, Express routes, etc. SDK requires Node.js `crypto` module.

Example workflow:
1. Create ProtectPay payer account: `POST /api/users`
2. Add tokenized payment method: `POST /api/payment-methods/users/{userId}`
3. Create recurring payment: `POST /api/recurring-payments?userId={userId}`
4. Background jobs auto-generate invoices and process payments

## Testing Conventions

Tests use **in-memory EF Core database** with **FakeItEasy** mocks and **FluentAssertions**:

```csharp
// Pattern from tests:
var options = new DbContextOptionsBuilder<ApplicationDbContext>()
    .UseInMemoryDatabase(databaseName: $"Test_{Guid.NewGuid()}")
    .Options;
using var context = new ApplicationDbContext(options);

var fakeDependency = A.Fake<IService>();
A.CallTo(() => fakeDependency.Method()).Returns(expectedResult);

var service = new ServiceUnderTest(context, fakeDependency);
var result = await service.Method();

result.Should().NotBeNull();
result.Value.Should().Be(expected);
```

Run tests: `dotnet test` (all tests) or `dotnet test --filter "FullyQualifiedName~TestClassName"`

## Build & Run Commands

```bash
# Build solution
dotnet build PaymentHub.sln

# Run API (with hot reload)
dotnet watch run --project PaymentHub.Api

# Run tests
dotnet test

# Generate migration
dotnet ef migrations add MigrationName --project PaymentHub.Api

# Apply migrations
dotnet ef database update --project PaymentHub.Api

# Generate OpenAPI spec (build-time)
dotnet run --project PaymentHub.Api -- --generate-openapi paymentapi.yaml
```

## Git Workflow & GitHub CLI

**CRITICAL RULES:** 
1. Always use GitHub CLI (`gh`) for creating pull requests and interacting with GitHub
2. **NEVER use GitKraken tools** - All git commands must be run via terminal/CLI (`git`, `gh` commands only)

### Branch Naming Convention
- `feature/[task or feature name]` - Feature/task branches (e.g., `feature/hsa-integration`, `feature/code-quality`)
- `fix/bug-name` - Bug fix branches
- `docs/topic` - Documentation branches

### Creating Pull Requests
Always use `gh pr create` command instead of web UI or GitKraken tools:

```bash
# Create PR with GitHub CLI (REQUIRED)
gh pr create --base development --head feature/code-quality \
  --title "fix: Brief descriptive title" \
  --body "Detailed description of changes"

# Check PR status
gh pr status

# List PRs
gh pr list

# View PR in browser
gh pr view --web
```

### Commit Message Convention
Follow conventional commits format:
- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Adding/updating tests
- `chore:` - Maintenance tasks

Example:
```bash
git commit -m "fix: Eliminate all 342 build warnings

- Add #nullable disable to ProPay models
- Fix migration naming conventions
- Add null-forgiving operators

Result: 342 warnings → 0 warnings
All 286 tests passing"
```

### Standard Workflow
1. Create feature branch from `development`
2. Make changes and commit with descriptive messages
3. Push branch: `git push -u origin branch-name`
4. Create PR using `gh pr create`
5. Address review feedback
6. Merge via GitHub UI after approval

## Configuration Management

The API supports multiple configuration sources (priority order):
1. Azure Key Vault (if `KeyVaultUri` in config)
2. User Secrets (development): `~/.microsoft/usersecrets/087d7690-8086-458a-9ddd-dc2a8d7fa5bd/secrets.json`
3. `appsettings.Development.json` / `appsettings.json`

Required secrets:
- `ConnectionStrings:NeonConnection` or `NEON_CONNECTION_STRING`
- `ProPay:BaseUrl`, `ProPay:CertificationString`, `ProPay:TerminalId`

## OpenAPI Generation

The project auto-generates OpenAPI spec during build via the `GenerateOpenApi` MSBuild target. See GenerateOpenApi.cs in `Build/` and Program.cs.

**CRITICAL RULE:** When modifying API controllers or DTOs (request/response models):
1. Run `dotnet build PaymentHub.Api` locally (not in CI)
2. The build will regenerate `PaymentHub.Api/paymentapi.yaml`
3. Commit the updated `paymentapi.yaml` file with your changes
4. This ensures the OpenAPI spec stays in sync with the actual API

The MSBuild target is disabled in CI (`CI=true` environment variable) because it requires runtime configuration.

Swagger is available at `/swagger` in all environments for spec access.

## Common Patterns to Follow

- **Always** call `CanFire()` before `Fire()` on state machines
- **Always** validate account access with `CanAccessUserAsync()` in multi-tenant operations
- **Always** track state changes via `IStateChangeService.LogStateChangeAsync()`
- **Always** check notification history with `INotificationTrackingService` before sending
- **Never** use lazy loading (not enabled in EF Core config)
- **Never** hardcode connection strings or API keys
- Use `ILogger<T>` with structured logging (Serilog configured)
- DTOs should be in `PaymentHub.Api.Models.DTOs` namespace
- Controller methods should return `ActionResult<T>` with proper HTTP status codes

## API Versioning and Design Guidelines

**Critical Rule: All API changes MUST be backward compatible (additive-only) unless creating a new version.**

### Current API Version
- **v1**: Current production version
- All endpoints use route: `api/v{version:apiVersion}/[controller]`
- Version can be specified via URL (`/api/v1/users`) or header (`X-API-Version: 1.0`)

### Breaking vs Non-Breaking Changes

**✅ ALLOWED (Non-Breaking Changes):**
- Adding optional query parameters
- Adding optional fields to request bodies
- Adding new fields to response bodies (clients must ignore unknown fields)
- Adding new endpoints
- Making required fields optional
- Adding new enum values (if clients handle unknowns)
- Adding new webhook event types

**❌ FORBIDDEN (Breaking Changes - Require v2):**
- Removing or renaming fields
- Changing field data types
- Making optional fields required
- Removing endpoints
- Changing HTTP status codes for existing endpoints
- Changing authentication requirements
- Modifying webhook payload structure

### Implementation Rules

When adding new features:
```csharp
// ✅ CORRECT: Add optional field with default
public class CreateInvoiceRequest
{
    public string UserId { get; set; }
    public decimal Amount { get; set; }
    public string? Notes { get; set; }  // NEW - optional, safe to add
    public bool SendEmail { get; set; } = true;  // NEW - optional with default
}

// ❌ WRONG: Breaking change requires v2
public class CreateInvoiceRequest
{
    public string InvoiceId { get; set; }  // Was "Id" - BREAKING!
    [Required]
    public string TaxId { get; set; }  // Was optional - BREAKING!
}
```

When creating a new version:
```csharp
// Create new controller with v2
[ApiController]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/[controller]")]
public class InvoicesV2Controller : BaseController
{
    // New implementation with breaking changes
}

// Mark v1 as deprecated but keep functional
[ApiController]
[ApiVersion("1.0", Deprecated = true)]
[Route("api/v{version:apiVersion}/[controller]")]
public class InvoicesController : BaseController
{
    [HttpGet("{id}")]
    public async Task<IActionResult> GetInvoice(string id)
    {
        // Add deprecation headers
        Response.Headers.Add("X-API-Deprecated", "true");
        Response.Headers.Add("X-API-Sunset-Date", "YYYY-MM-DD");
        Response.Headers.Add("X-API-Migration-Guide", "https://docs.paymentapp.example/migration/v1-to-v2");
        
        // Original implementation continues to work
    }
}
```

### Webhook Contract Rules
**Never modify existing webhook payload structure.** Webhooks must maintain backward compatibility:
```json
{
  "eventType": "payment.success",
  "eventId": "evt_123",
  "timestamp": "2026-02-01T10:30:00Z",
  "data": {
    "invoiceId": "inv_123",
    "amount": 100.00
    // ✅ OK to add new fields here
    // ❌ NEVER remove or rename existing fields
  }
}
```

### Before Making API Changes - Checklist
1. Is this change additive (adding optional fields/params)?
   - ✅ If yes: Proceed with change to v1
   - ❌ If no: Create v2 controller
2. Does this affect webhook payloads?
   - Only add new fields, never modify existing structure
3. Will existing client code break?
   - If yes: Must create v2
4. Are new fields optional with sensible defaults?
5. Update OpenAPI spec (regenerated automatically)
6. Document change in API changelog

### Reference Documentation
- Full API Design Guidelines: `.github/API-GUIDELINES.md`
- Review this document before making any API changes
- Use it as a checklist during code reviews
