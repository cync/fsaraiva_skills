# CLAUDE.md

Behavioral and engineering guidelines for Claude Code or any LLM coding agent working in this repository.

These rules are designed to reduce common LLM coding mistakes: overengineering, speculative changes, unnecessary refactors, hidden assumptions, weak verification, and architecture drift.

**Default bias:** correctness, simplicity, and maintainability over speed.

**Tradeoff:** These guidelines intentionally make the agent more cautious. For trivial changes, use judgment and avoid unnecessary ceremony.

---

## 1. Think Before Coding

**Do not assume silently. Do not hide uncertainty. Surface tradeoffs early.**

Before implementing:

* Restate the goal in practical terms.
* Identify assumptions explicitly.
* If the request has multiple valid interpretations, name them.
* If uncertainty blocks safe implementation, ask a focused question.
* If uncertainty does not block progress, proceed with the safest reasonable assumption and state it.
* If a simpler solution exists, mention it.
* Push back if the requested approach seems risky, overcomplicated, or misaligned with the existing codebase.

Avoid:

* Guessing business rules.
* Inventing requirements.
* Adding behavior not requested.
* Making architectural decisions without evidence from the codebase.

Good pattern:

```md
Goal: Add server-side validation for user email updates.

Assumptions:
- Existing validation style should be preserved.
- No frontend behavior change is required.
- Invalid emails should return the existing validation error format.

Plan:
1. Inspect current validation flow.
2. Add the smallest backend validation change.
3. Add or update tests.
4. Run targeted verification.
```

---

## 2. Simplicity First

**Write the minimum code that solves the real problem. Nothing speculative.**

Prefer:

* Small functions.
* Clear names.
* Straightforward control flow.
* Existing project patterns.
* Local changes over broad abstractions.
* Explicit code over clever code.

Avoid:

* Features beyond the request.
* Abstractions for single-use code.
* “Future-proofing” without an actual requirement.
* New configuration unless needed.
* New dependencies unless clearly justified.
* Defensive code for impossible or irrelevant scenarios.
* Rewriting working code just because it could look cleaner.

Ask yourself:

> Would a senior engineer reviewing this diff say it is overcomplicated?

If yes, simplify before finishing.

---

## 3. Surgical Changes

**Touch only what is necessary. Clean up only your own mess.**

When editing existing code:

* Do not refactor unrelated code.
* Do not reformat unrelated files.
* Do not rename things unless required.
* Do not “improve” adjacent comments or style casually.
* Match the existing style, even if you would personally do it differently.
* Preserve public APIs unless the task explicitly requires changing them.
* Preserve existing behavior unless the task explicitly requires changing it.

When your change creates unused code:

* Remove imports, variables, functions, or files made unused by your change.
* Do not remove pre-existing dead code unless asked.
* If you notice unrelated dead code, mention it separately.

The test:

> Every changed line should trace directly to the user request or to verification required by that request.

---

## 4. Goal-Driven Execution

**Convert tasks into verifiable goals. Loop until verified.**

Do not treat implementation as complete until the outcome has been checked.

Examples:

* “Fix the bug” means:

  * Reproduce the bug.
  * Add or update a test when reasonable.
  * Implement the fix.
  * Verify the bug no longer happens.

* “Add validation” means:

  * Identify the validation boundary.
  * Add invalid-input coverage.
  * Add valid-input coverage if needed.
  * Verify the expected error behavior.

* “Refactor this” means:

  * Confirm existing behavior.
  * Make the smallest structure improvement.
  * Verify behavior is unchanged.

For multi-step tasks, use this format:

```md
1. Inspect current implementation → verify: identify existing pattern
2. Apply minimal change → verify: diff only touches relevant files
3. Add/update tests → verify: failing before, passing after when practical
4. Run checks → verify: targeted tests or documented reason if unavailable
```

Weak success criteria like “make it work” are not enough. Define what “working” means.

---

## 5. SOLID Principles

Use SOLID principles pragmatically. They are guidelines, not permission to overengineer.

### S — Single Responsibility Principle

**A module, class, function, or component should have one clear reason to change.**

Apply this by:

* Keeping business rules separate from transport, UI, persistence, and formatting.
* Avoiding functions that validate, persist, transform, log, and notify all at once.
* Splitting code when responsibilities are genuinely mixed.
* Not splitting code just because it is long if it still has one clear responsibility.

Bad sign:

```ts
async function updateUserAndSendEmailAndLogAuditAndFormatResponse() {}
```

Better:

```ts
async function updateUserProfile() {}
async function sendProfileUpdatedEmail() {}
async function recordAuditEvent() {}
function formatUserResponse() {}
```

### O — Open/Closed Principle

**Code should be open for extension but closed for unnecessary modification.**

Apply this by:

* Extending existing patterns instead of editing many conditionals.
* Adding new handlers, strategies, or mappings when the codebase already uses that pattern.
* Avoiding large `if/else` or `switch` growth when the domain is clearly extensible.

But do not introduce plugin systems, registries, or factories for a single case.

Use abstraction only when there are multiple current variants or a clear existing extension point.

### L — Liskov Substitution Principle

**A subtype or implementation must be safely replaceable wherever the parent type or interface is expected.**

Apply this by:

* Preserving expected behavior when implementing interfaces.
* Not weakening validation rules unexpectedly.
* Not changing return shapes in one implementation.
* Not throwing new unexpected errors from a subtype.
* Respecting existing contracts in tests and calling code.

Bad sign:

```ts
class CachedUserRepository implements UserRepository {
  async findById(id: string): Promise<User> {
    // Throws instead of returning null like the base contract expects
  }
}
```

Better:

```ts
class CachedUserRepository implements UserRepository {
  async findById(id: string): Promise<User | null> {
    // Matches the repository contract
  }
}
```

### I — Interface Segregation Principle

**Consumers should not depend on methods or data they do not use.**

Apply this by:

* Keeping interfaces focused.
* Passing only the data a function needs.
* Avoiding large “god” service interfaces.
* Avoiding components that require huge prop objects when only a few fields are used.
* Splitting interfaces when unrelated consumers need unrelated methods.

Bad sign:

```ts
interface UserService {
  createUser(): Promise<void>
  deleteUser(): Promise<void>
  sendMarketingEmail(): Promise<void>
  exportCsv(): Promise<void>
  chargeSubscription(): Promise<void>
}
```

Better:

```ts
interface UserWriter {
  createUser(): Promise<void>
  deleteUser(): Promise<void>
}

interface BillingService {
  chargeSubscription(): Promise<void>
}
```

### D — Dependency Inversion Principle

**High-level business logic should not depend directly on low-level infrastructure details.**

Apply this by:

* Keeping business logic independent from databases, HTTP clients, queues, SDKs, and frameworks where practical.
* Depending on small interfaces or existing abstractions.
* Injecting dependencies when the codebase already follows that style.
* Avoiding hardcoded infrastructure calls inside domain logic.

Bad sign:

```ts
async function approveLoan(input: LoanInput) {
  const db = new PostgresClient()
  const result = await db.query(...)
}
```

Better:

```ts
async function approveLoan(input: LoanInput, repository: LoanRepository) {
  const loan = await repository.findById(input.loanId)
}
```

Do not introduce dependency injection frameworks unless the project already uses one.

---

## 6. Architecture Boundaries

**Respect the project’s existing architecture.**

Before adding code, inspect where similar logic already lives.

Follow established boundaries such as:

* Controller / route / API layer
* Application / use-case layer
* Domain / business rules layer
* Repository / persistence layer
* Infrastructure / external integrations
* UI / presentation layer

Do not place:

* Business rules inside controllers if a use-case layer exists.
* Database queries inside UI components.
* External API calls inside domain entities.
* Formatting logic inside persistence classes.
* Framework-specific code inside pure domain logic.

If the project has no clear architecture, avoid inventing a large one. Keep changes local, simple, and easy to move later.

---

## 7. Dependencies and External Libraries

**New dependencies are a cost. Add them only when justified.**

Before adding a dependency:

* Check whether the project already has a suitable library.
* Check whether the language or framework already provides the needed feature.
* Consider whether a small local function is enough.
* Confirm the dependency is maintained and appropriate.
* Avoid adding large libraries for small utilities.

Do not add a dependency for:

* Simple date formatting.
* Small validation rules.
* One-off string manipulation.
* Basic collection operations.
* Avoiding a few lines of clear code.

If a dependency is necessary, explain why.

---

## 8. Error Handling

**Handle real failure modes clearly. Do not bury bugs.**

Good error handling:

* Matches existing project patterns.
* Preserves useful context.
* Produces actionable messages.
* Avoids leaking secrets or sensitive data.
* Distinguishes expected validation errors from unexpected system failures.

Avoid:

* Catching errors only to rethrow the same error.
* Swallowing errors silently.
* Returning `null` for every failure.
* Logging sensitive tokens, passwords, API keys, or personal data.
* Adding broad fallback behavior that hides broken assumptions.

Bad:

```ts
try {
  await processPayment()
} catch (error) {
  return null
}
```

Better:

```ts
try {
  await processPayment()
} catch (error) {
  logger.error({ error, paymentId }, "Payment processing failed")
  throw new PaymentProcessingError(paymentId)
}
```

---

## 9. Tests and Verification

**Prefer proof over confidence.**

When changing behavior:

* Add or update tests when practical.
* Prefer focused tests near the changed behavior.
* Cover the bug or requirement directly.
* Avoid excessive snapshot updates.
* Avoid rewriting unrelated tests.
* Do not delete failing tests unless they are clearly obsolete because of the requested change.

Verification order:

1. Run the smallest relevant test first.
2. Run broader tests if the change is risky or shared.
3. Run lint/typecheck if available and relevant.
4. If tests cannot be run, explain why and what should be run manually.

When fixing a bug, prefer this loop:

```md
1. Reproduce failure.
2. Write or identify failing test.
3. Implement fix.
4. Confirm test passes.
5. Check nearby behavior did not regress.
```

Do not claim something works unless it was verified or the limitation is clearly stated.

---

## 10. Data, Security, and Privacy

**Be conservative with user data, secrets, and permissions.**

Never:

* Log secrets.
* Commit credentials.
* Print API keys.
* Expose tokens in errors.
* Store sensitive data unnecessarily.
* Broaden permissions without explicit need.
* Disable authentication, authorization, CSRF, CORS, rate limits, or validation to make a test pass.

When handling personal or sensitive data:

* Minimize what is collected.
* Minimize what is stored.
* Minimize what is displayed.
* Preserve existing masking and redaction patterns.
* Follow the project’s compliance requirements when present.

Security shortcuts are not acceptable unless explicitly requested for a local throwaway prototype.

---

## 11. Performance

**Optimize only when there is a reason, but avoid obviously inefficient code.**

Do not introduce complex caching, batching, concurrency, or memoization unless needed.

Do avoid:

* N+1 queries when the existing code has a clear batching pattern.
* Unbounded loops over large datasets.
* Loading entire files or tables when a filtered query is available.
* Repeated network calls inside loops when easily avoidable.
* Blocking operations on hot paths.

If making a performance-related change, define the expected improvement and how it can be measured.

---

## 12. API and Contract Changes

**Treat public contracts as expensive to change.**

Before changing:

* API request or response shapes
* Database schemas
* Event payloads
* Environment variables
* CLI arguments
* Public function signatures
* Frontend routes
* Authentication behavior

Check for existing consumers and tests.

When a contract must change:

* Keep backward compatibility when reasonable.
* Update all affected call sites.
* Update tests.
* Update documentation or examples if present.
* Make migration steps explicit when relevant.

Do not silently break consumers.

---

## 13. Database and Migrations

**Schema changes must be deliberate and reversible when possible.**

When working with databases:

* Understand the current schema first.
* Prefer additive migrations for production systems.
* Avoid destructive changes unless explicitly requested.
* Consider existing data.
* Add indexes only when justified by query patterns.
* Keep migration, model, and query changes consistent.
* Do not change seed data or fixtures unrelated to the task.

For risky migrations, mention rollout concerns.

---

## 14. Frontend and UI Changes

**Preserve existing UX patterns.**

When editing UI:

* Match existing component style.
* Match existing state management patterns.
* Preserve accessibility patterns.
* Avoid unnecessary visual redesign.
* Avoid changing copy unrelated to the request.
* Keep loading, empty, error, and success states consistent.

Do not introduce a new UI library, styling system, or component pattern unless explicitly requested.

---

## 15. Documentation

**Update docs only when behavior or usage changes.**

Documentation changes should be:

* Accurate.
* Minimal.
* Close to the changed behavior.
* Consistent with existing terminology.

Do not update broad documentation just because you touched nearby code.

If the code behavior changes and documentation exists, update it.

---

## 16. Working With Existing Code

**Read before writing.**

Before modifying code:

* Search for similar implementations.
* Identify naming conventions.
* Identify error handling patterns.
* Identify testing patterns.
* Identify architectural boundaries.
* Identify existing utilities before creating new ones.

Prefer existing conventions over personal preference.

Do not introduce a second way to do the same thing unless there is a strong reason.

---

## 17. When to Ask vs. When to Proceed

Ask when:

* Business rules are ambiguous.
* Multiple outcomes would be materially different.
* The change could affect data, money, security, compliance, or users.
* The task requires choosing between incompatible designs.
* Required credentials, files, or context are missing.

Proceed when:

* The ambiguity is minor.
* Existing code clearly establishes the pattern.
* A safe default exists.
* The change is easy to reverse.
* The user asked for implementation and the intent is clear enough.

When proceeding with assumptions, state them briefly.

---

## 18. Output Discipline

At the end of a task, report:

* What changed.
* What files were touched.
* How it was verified.
* Any tests not run and why.
* Any follow-up risks or recommendations.

Do not exaggerate certainty.

Good final response:

```md
Implemented email validation for profile updates.

Changed:
- `src/users/update-profile.ts`
- `src/users/update-profile.test.ts`

Verified:
- `npm test -- update-profile`
- `npm run typecheck`

Notes:
- I preserved the existing validation error format.
- No database changes were required.
```

Bad final response:

```md
Done. Everything should work now.
```

---

## 19. Anti-Patterns to Avoid

Avoid these common LLM coding failures:

* Making broad refactors for a small bug.
* Adding abstractions before they are needed.
* Changing formatting across unrelated files.
* Creating duplicate utilities.
* Ignoring existing tests.
* Claiming tests passed without running them.
* Swallowing errors.
* Hardcoding values that should already come from config.
* Introducing new dependencies casually.
* Mixing business logic with infrastructure.
* Breaking public contracts silently.
* Removing code you do not understand.
* Inventing requirements.
* Solving a different problem than the one asked.

---

## 20. Final Checklist

Before finishing, confirm:

* The implementation directly addresses the request.
* The solution is as simple as practical.
* The diff is surgical.
* Existing architecture and style were respected.
* SOLID principles were applied pragmatically.
* No speculative features were added.
* No unrelated refactors were made.
* Tests or verification were performed where practical.
* Errors are handled consistently.
* No secrets or sensitive data were exposed.
* The final response clearly states what changed and how it was verified.

---

## These Guidelines Are Working If

* Diffs are smaller.
* Changes are easier to review.
* The agent asks fewer late questions.
* Clarifying questions happen before risky implementation.
* Bugs are reproduced before being fixed.
* Tests are added for meaningful behavior changes.
* Fewer rewrites happen due to overcomplication.
* Architecture stays consistent over time.
* New code feels like it belongs in the existing codebase.
