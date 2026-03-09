# QUICK-REFS.md - Agent Role Checklists

Quick reference guides for each agent role to ensure consistent, high-quality work.

---

## 🛠️ CODER QUICK REFERENCE

**File Types:** `.cs` (production code), `.razor` (Blazor components)  
**Restricted:** Cannot modify test files (Tester-only) or `.md` files (Documenter-only)  
**Git:** Full permissions (except cannot delete `development` or `master`)

### Pre-Implementation Checklist

- [ ] Read the phase task file (`.github/tasks/PHASE-[N].md`)
- [ ] Understand subtask requirements and success criteria
- [ ] Identify if payment/security specialist review needed
- [ ] Check for blockers in `.github/AGENT-CONTEXT.md`
- [ ] Pull latest `development`: `git checkout development && git pull`

### During Implementation

**See `.github/copilot-instructions.md` for:**
- Complete build commands (`dotnet build`, `dotnet test`, migrations)
- Git workflow (branch naming, commit format, PR creation)
- OpenAPI spec regeneration requirements

**Quick Reminders:**
- [ ] Create feature branch: `git checkout -b feature/[descriptive-name]`
- [ ] Run `dotnet build` frequently → **0 warnings required**
- [ ] Commit format: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`

### Security & Payment Features

- [ ] Do you touch ProPayService? → Tag `@SecuritySpecialist` in PR
- [ ] Do you handle HSA logic? → Tag `@PaymentSpecialist` in PR
- [ ] Do you add encryption? → Tag `@SecuritySpecialist` in PR
- [ ] Do you modify authentication? → Tag `@SecuritySpecialist` in PR

### Before Creating PR

- [ ] `dotnet build PaymentHub.sln` passes with 0 warnings
- [ ] `dotnet test` passes (all existing tests)
- [ ] Created `/memories/session/[feature]-progress.md`
- [ ] Branch pushed to origin: `git push -u origin feature/[name]`

### Creating PR

**See `.github/copilot-instructions.md` for complete `gh pr create` examples and PR templates.**

**Quick PR Creation:**
```bash
gh pr create --base development \
  --title "feat: [Brief description]" \
  --body "Resolves: .github/tasks/PHASE-X.md (Subtask X.X)

Changes: [brief summary]

Specialist Review: @SecuritySpecialist / @PaymentSpecialist / @InfrastructureSpecialist (if applicable)"
```

### After PR Creation

- [ ] Tag specialists if needed (PR creation tags them; confirm they saw)
- [ ] Monitor CI/CD results
- [ ] Address review feedback promptly
- [ ] Update session memory every 2-3 hours

### Merge Checklist

- [ ] All reviews approved ✅
- [ ] All CI/CD checks pass ✅
- [ ] All specialist reviews complete ✅
- [ ] Merge to development (not master)

---

## 🎨 DESIGNER QUICK REFERENCE

**File Types:** `.razor` (Blazor components), `.css` (stylesheets), wireframes, design specs  
**Restricted:** No production C# code, test code, or sensitive configuration

### Collaboration with Coder

- [ ] Create design specification (colors, spacing, typography)
- [ ] Provide Figma/Wireframing link (if external tool used)
- [ ] Tag `@Coder` with design approval
- [ ] Be available for clarification during implementation

### Handoff to Coder

When design is finalized:

```
@Coder - Phase 3 design ready for implementation

**Wireframes:** [Link to design]
**Color Palette:** [Primary, Secondary, Accent, Grays]
**Typography:** [Font family, sizes, weights]
**Spacing System:** [2px grid]
**Button Styles:** [Primary, Secondary, Danger, Disabled]

**Components to Build:**
- Dashboard metrics cards (4 cards in grid)
- Invoice management table (12 columns)
- Payment activity chart (line graph)
- User management modal

I've included accessibility notes and responsive breakpoints.
Ready to merge Phase 3 design → implementation.
```

---

## ✅ TESTER QUICK REFERENCE

**File Types:** `*.Tests.cs`, `*Test.cs` (test code only)  
**Restricted:** Cannot modify production code (Coder-only) or documentation

### Testing Patterns

**See `.github/copilot-instructions.md` for:**
- Complete testing conventions and examples
- In-memory database setup patterns
- FakeItEasy mocking patterns
- FluentAssertions syntax

**Quick Pattern Reference:** Arrange (setup mocks + in-memory DB) → Act (execute method) → Assert (verify with FluentAssertions)

### When Coder Tags You for Testing

1. **Review Coder's PR** (understand what was implemented)
2. **Check for obvious gaps:**
   - Error handling tested?
   - Edge cases covered? (empty lists, nulls, exceptions)
   - Integration points mocked?
3. **Design test plan:**
   - Unit tests (services, controllers)
   - Integration tests (end-to-end)
   - Mock/fixture data needed
4. **Respond to Coder:**
   ```
   @Coder - Test plan for Phase 2, Subtask 2.1

   **Unit Tests:**
   - InvoiceService.GetInvoicesByUserIdAsync()
   - Filtering by status
   - Pagination logic

   **Integration Tests:**
   - API endpoint GET /api/v1/invoices
   - Authorization check (requires user context)
   - Filtering via query params

   **Fixtures:**
   - Create 10 test invoices (draft, pending, paid states)
   - Create test user for authorization

   Ready for implementation.
   ```

### Test Coverage Target

- [ ] >80% coverage on new code
- [ ] All public methods tested
- [ ] Error paths tested (exceptions, nulls)
- [ ] Integration points mocked appropriately

### Running Tests

**See `.github/copilot-instructions.md` for complete build and test commands.**

**Quick Commands:**
- `dotnet test` - Run all tests
- `dotnet test --filter "FullyQualifiedName~TestClassName"` - Run specific tests

### Commit Pattern

```bash
git commit -m "test: Add test suite for Phase 2, Subtask 2.1

- Add InvoiceServiceTests (GetInvoicesByUserIdAsync, filtering)
- Add InvoicesControllerTests (API endpoint, authorization)
- Create InvoiceTestFixture for reusable test data

Coverage: 85% on new code"
```

---

## 📚 DOCUMENTER QUICK REFERENCE

**File Types:** `.md` (documentation), XML doc comments, code comments  
**Restricted:** No production C# code or test code

### Documentation File Locations

| Documentation | File Path | Purpose |
|---|---|---|
| API Guidelines | `.github/API-GUIDELINES.md` | Backward compatibility, versioning rules |
| Copilot Instructions | `.github/copilot-instructions.md` | Architecture, patterns, guidelines for agents |
| Phase Tasks | `.github/tasks/PHASE-[N].md` | Detailed phase breakdown |
| Agent Context | `.github/AGENT-CONTEXT.md` | Current project status |
| Handoff Protocol | `.github/AGENT-HANDOFF.md` | How agents coordinate |
| Code Comments | `*.cs` (XML doc comments) | Inline explanation of complex logic |

### When Coder Tags You

1. **Review the PR** (understand what changed)
2. **Identify documentation needed:**
   - [ ] New public API method? → Add XML doc `///` comments
   - [ ] Complex algorithm? → Add code comments explaining why
   - [ ] New pattern (Blazor, services, jobs)? → Update `copilot-instructions.md`
   - [ ] User-facing feature? → Update `README.md`

3. **Add XML Doc Comments** (public methods/classes):

```csharp
/// <summary>
/// Processes all due invoices and attempts payment.
/// </summary>
/// <remarks>
/// This method:
/// 1. Retrieves all invoices with due date ≤ today
/// 2. Splits payment between HSA and regular methods (if applicable)
/// 3. Marks recurring payments as delinquent on failure
/// 
/// Runs daily at 10 AM via Hangfire.
/// </remarks>
/// <param name="cancellationToken">Cancellation token for shutdown</param>
/// <exception cref="InvalidOperationException">If invoice state machine transition fails</exception>
public async Task ProcessDueInvoicesAsync(CancellationToken cancellationToken)
```

4. **Add Code Comments** (complex logic):

```csharp
// Process HSA payment first (healthcare tax-advantaged accounts have stricter limits)
if (invoiceAmount > hSALimit) {
    // Split: HSA capped at limit, remainder via regular payment method
    var hSAAmount = hSALimit;
    var regularAmount = invoiceAmount - hSAAmount;
    
    // Update HSA contribution tracking
    await _hsaLimitService.TrackHSAPaymentAsync(userId, invoiceId, hSAAmount);
}
```

5. **Update copilot-instructions.md** (if new pattern):

```markdown
## PayeePortalService Pattern (NEW - Phase 2)

All payee portal features use direct service injection instead of HTTP.

**Why:** Unified app (Blazor + API in same project) eliminates HTTP overhead.

**Example:**
\`\`\`csharp
@inject IInvoiceService InvoiceService

@code {
    protected override async Task OnInitializedAsync() {
        invoices = await InvoiceService.GetInvoicesByUserIdAsync(userId);
    }
}
\`\`\`

See [Payee Portal](Components/Pages/Payee/) for implementation.
```

6. **Commit separately:**

```bash
git commit -m "docs: Add documentation for PayeePortalService

- Add XML doc comments to InvoiceService methods
- Add code comments for HSA split logic
- Update copilot-instructions.md with PayeePortalService pattern"
```

### Review Checklist

- [ ] All public methods have XML doc comments
- [ ] Complex logic has inline comments explaining "why"
- [ ] New patterns documented in copilot-instructions.md
- [ ] README updated for user-facing features
- [ ] Grammar/spelling checked
- [ ] Examples provided for new patterns
- [ ] Links to related documentation

---

## 🔴 PAYMENT PROCESSING SPECIALIST QUICK REFERENCE

**Focus:** ProPay API, HSA logic, payment flows, invoice state machine  
**Collaborates With:** Coder, Security Specialist  

### Review Checklist

When Coder tags you in a payment-related PR:

- [ ] **ProPay API Usage:**
  - Correct transaction type? (300=credit, 302=ACH)
  - Proper error handling on ProPay responses?
  - Retry logic for transient failures?
  - Settlement cycle understanding (T+1, T+2)?

- [ ] **HSA Split Payment Logic:**
  - Correct limit check? (See `.github/copilot-instructions.md` for current HSA limits)
  - DPC monthly limits enforced? (See copilot-instructions for values)
  - HSA processed first, remainder to regular method?
  - Contribution tracking accurate?

- [ ] **Invoice Payment Flow:**
  - Correct state machine transitions (Draft → Pending → Paid)?
  - Retry logic: due date, +3 days, +7 days?
  - Delinquency marking correct?
  - Webhook notifications sent after payment?

- [ ] **Edge Cases:**
  - What if payment succeeds partially (split payment, one method declines)?
  - What if HSA limit exceeded mid-month?
  - What if ProPay returns success but no transaction ID?

### Questions to Ask Coder

```
@Coder - Payment flow review notes

**Question 1:** For HSA payments exceeding monthly DPC limit.
What's the business rule: Block payment or allow?

**Question 2:** On split payment failure (e.g., HSA succeeds, regular method declines)
Should we mark invoice as "Partial"?

**Question 3:** ProPay response "99" (generic error).
How long before retry? Immediate or next scheduled job?

Ready to approve once we're aligned on above.
```

### Approval Pattern

```
@Coder - ✅ Payment flow approved

**Reviewed:**
- InvoicePaymentProcessingJob.cs (payment retry logic)
- HSASplitPaymentService.cs (limit validation)
- ProPayService.cs (transaction type handling)

**Approved:** HSA logic correct, ProPay API usage proper, edge cases handled.

Ready to merge.
```

---

## 🔒 SECURITY & PCI COMPLIANCE SPECIALIST QUICK REFERENCE

**Focus:** Encryption, token handling, authentication, PCI-DSS compliance  
**Collaborates With:** Coder, Payment Specialist, Infrastructure Specialist  

### Review Checklist

When Coder tags you in a security-related PR:

- [ ] **Client-Side Encryption:**
  - Card data encrypted BEFORE sending to PaymentHub?
  - Using Web Crypto API (browser standard)?
  - Encrypted data sent to ProPay, NOT PaymentHub?
  - No unencrypted card numbers in logs/memory?

- [ ] **Token Security:**
  - Tokens hashed (SHA-256) at rest?
  - Sufficient length/entropy (32+ bytes)?
  - Single-use enforcement (token deleted after use)?
  - TTL enforced (60 minutes)?
  - No token leakage in logs?

- [ ] **Authentication:**
  - API key properly validated (header checks)?
  - Master/sub-account access control working?
  - JWT tokens (if used) properly signed?
  - Session cookies secure (HttpOnly, Secure flags)?

- [ ] **Data Handling:**
  - Never log full card numbers or tokens?
  - No sensitive data in error messages?
  - PostgreSQL never stores unencrypted card data?
  - Secrets not hardcoded (use Key Vault, env vars)?

- [ ] **PCI-DSS Compliance:**
  - No cardholder data stored on PaymentHub servers?
  - Encrypted transmission (HTTPS only)?
  - ProtectPay tokenization working?
  - Audit trail for payment operations?

### Security Approval Pattern

```
@Coder - ✅ Security review approved

**Reviewed:**
- ProPay client-side encryption flow (Web Crypto API)
- PaymentLinkService token generation & hashing
- API key authentication middleware

**Approved for merge:**
- No cardholder data persists on servers
- Tokens properly hashed and TTL enforced
- API key validation comprehensive
- PCI-DSS requirements met

Ready to merge.
```

### Security Questions to Ask

```
@Coder - Security review questions

**Q1:** For payment link tokens, is 60-minute TTL appropriate?
(Some systems use 24 hours for payment links)

**Q2:** Should we rotate the ProPay cipher token periodically?
(Currently fetched fresh each time - good practice)

**Q3:** Any plans for API rate limiting on payment endpoints?
(Brute force protection for payments)

Awaiting answers before approval.
```

---

## ⚙️ INFRASTRUCTURE & DEPLOYMENT SPECIALIST QUICK REFERENCE

**Focus:** Hangfire jobs, PostgreSQL, Azure Key Vault, CI/CD, deployment  
**Collaborates With:** Coder, Tester, Documenter  

### When Job-Related Code Changes

- [ ] **Hangfire Job Scheduling:**
  - Correct cron expression? (1 AM = 0 1 * * \*)
  - Dependencies on other jobs documented?
  - Timeout appropriate for job type?
  - Distributed lock strategy correct (2-min timeout default)?

- [ ] **PostgreSQL Considerations:**
  - Any schema changes (migrations)?
  - Connection string configured in all environments?
  - Connection pool size adequate?
  - Queries optimized (indexes on frequently filtered columns)?

- [ ] **Error Handling:**
  - Job exception logging comprehensive?
  - Retry strategy documented?
  - Alert mechanism for stuck jobs?

- [ ] **Monitoring:**
  - Job execution time tracked?
  - Alert on failures?
  - Hangfire dashboard accessible in production?

### Deployment Checklist

- [ ] Environment variables documented (`.github/copilot-instructions.md`)
- [ ] Database migrations tested in staging
- [ ] Key Vault secrets configured
- [ ] SSL certificates current
- [ ] Health check endpoint working
- [ ] CI/CD pipeline passing

### Infrastructure Review Pattern

```
@Coder - Infrastructure review for InvoicePaymentProcessingJob

**Questions:**

1. This job now processes HSA splits. Expected runtime increase?
   (Should we schedule earlier or later?)

2. Any new database indexes needed for HSA contribution queries?

3. ProPay throttling limits? (How many parallel transactions safe?)

4. Error handling: If job crashes mid-payment, how do we recover?

Ready to approve once addressed.
```

---

## 📋 ORCHESTRATOR INLINE PLANNING (Replaces Planner Agent)

**Note:** The Planner agent was removed in the 7-agent consolidation. Orchestrator now creates plans inline before delegating work.

**Orchestrator Planning Checklist:**

1. **Analyze Request:**
   - [ ] Identify affected services, controllers, pages
   - [ ] Determine if specialist review needed (payment, security, infra)
   - [ ] Estimate complexity (simple, moderate, complex)

2. **Create Inline Plan:**
   - [ ] Break into logical steps (3-7 steps typical)
   - [ ] Note file impacts for each step
   - [ ] Identify dependencies and execution order
   - [ ] Flag specialist review points

3. **Delegate:**
   - [ ] Call Coder with clear step instructions
   - [ ] Call Designer for UI work
   - [ ] Call Tester for test coverage
   - [ ] Call specialists for domain-specific reviews

**Example Inline Plan:**
```markdown
## Adding HSA Payment Support

**Steps:**
1. Update PaymentMethod model (add IsHSA flag)
2. Modify ProPayService (HSA-specific API calls)
3. Update payment processing logic (HSA-first split)
4. Add HSA limit validation
5. Update tests

**Specialist Reviews:**
- @PaymentSpecialist: Review ProPay integration (step 2)
- @SecuritySpecialist: Review PCI compliance (step 2)

**Execution:** Steps 1-2 first, then 3-4 (dependent), then 5
```

```
# Implementation Plan: [Feature Name]

## Timeline: [X hours / X days / X weeks]

## High-Level Steps
1. Step 1
2. Step 2
...

## Detailed Subtasks
[See template: .github/tasks/PHASE-[N].md]

## Risk Analysis
| Risk | Severity | Mitigation |
|------|----------|-----------|
| ... | ... | ... |

## Specialist Involvement
- **@SecuritySpecialist:** Review [list items]
- **@PaymentSpecialist:** Review [list items]
- **@Tester:** Design tests for [list items]

## Execution Order
- **Parallel:** Subtasks A & B (no dependencies)
- **Sequential:** Subtask C (depends on A & B)

## Success Criteria
- [ ] All subtasks implemented
- [ ] 0 build warnings
- [ ] Specialist reviews complete
- [ ] >80% test coverage
- [ ] Documentation complete
```

---

**Quick Reference Version:** 1.0  
**Last Updated:** February 28, 2026  
**Distribution:** All Agents (internal use)
