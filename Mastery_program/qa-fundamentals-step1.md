# QA Fundamentals: Review Guide

*A senior-tester refresher with exercises and real scenarios. Read a section, do the exercises, then check the answer key at the end.*

---

## 1. Mindset First

A tester's job is **not** to "find bugs". It is to **provide information about quality and risk** so the team can make good decisions.

| Term | Focus | Example |
|---|---|---|
| **QA (Quality Assurance)** | Process: preventing defects | Defining a Definition of Done, reviewing requirements |
| **QC (Quality Control)** | Product: detecting defects | Running test cases, verifying a build |
| **Testing** | Activity: executing and evaluating software | Exploratory session on the checkout |

**Senior habits to build now:**
- Question requirements *before* code exists (shift-left).
- Think in **risk**: what breaks the business most? Test that first.
- Never say "it works". Say "it works for these inputs, in this environment, under these conditions."
- Be precise. Vague reports waste everyone's time.

---

## 2. SDLC, STLC and Agile

**SDLC** (Software Development Life Cycle): Requirements → Design → Development → Testing → Deployment → Maintenance.

**STLC** (Software Testing Life Cycle):
1. Requirement analysis (find ambiguities, define testable criteria)
2. Test planning (scope, strategy, risks, resources)
3. Test design (cases, data, environments)
4. Environment setup (and smoke check)
5. Test execution (run, log defects, retest)
6. Test closure (metrics, lessons learned)

**In Agile/Scrum**, testing is continuous. QA participates in:
- **Refinement**: asks "what happens if...?" and clarifies acceptance criteria
- **Planning**: estimates testing effort
- **Sprint**: tests stories as soon as they're ready
- **Review/Retro**: demos, improves process

**Definition of Ready (DoR)** = a story can enter the sprint. **Definition of Done (DoD)** = a story can be called finished (code reviewed, tested, deployed to staging, docs updated, etc.).

### Exercise 2.1
Read this story and list **at least 5 questions** you'd ask in refinement:

> *"As a user, I want to reset my password so I can access my account again."*

---

## 3. The 7 Testing Principles (ISTQB)

1. **Testing shows the presence of defects, not their absence.**
2. **Exhaustive testing is impossible.** Use risk and techniques to choose.
3. **Early testing saves time and money.**
4. **Defects cluster.** A few modules usually hold most bugs.
5. **Pesticide paradox.** Repeating the same tests stops finding new bugs; refresh them.
6. **Testing is context-dependent.** A banking app and a game need different approaches.
7. **Absence-of-errors fallacy.** A bug-free product that doesn't meet user needs is still a failure.

---

## 4. Test Levels and the Test Pyramid

| Level | Who usually does it | What it checks |
|---|---|---|
| **Unit** | Developers | One function/class in isolation |
| **Integration** | Devs + QA | Modules/services talking to each other (API ↔ DB) |
| **System** | QA | The whole application end to end |
| **Acceptance (UAT)** | Business/users/QA | Does it meet business needs? |

**Test pyramid** (healthy automation distribution):

```
        /\        Few UI/E2E tests   (slow, brittle, expensive)
       /  \
      /----\      Some API/integration tests
     /      \
    /--------\    Many unit tests    (fast, cheap, stable)
```

**Anti-pattern:** the "ice cream cone", mostly manual/UI tests and few unit tests. It's slow and flaky.

---

## 5. Types of Testing

**Functional** (what the system does)
- **Smoke**: quick check that the build is stable enough to test further ("does it start? can I log in?").
- **Sanity**: narrow check after a small change/fix to confirm it works.
- **Regression**: confirm that existing features still work after changes.
- **Retest (confirmation)**: re-run the failed test after the fix.
- **Exploratory**: simultaneous learning, test design, and execution.
- **UAT**: business validation.

**Non-functional** (how well it works)
- **Performance**: load, stress, spike, endurance
- **Security**: authentication, authorization, injection, data exposure
- **Usability / Accessibility**: WCAG, keyboard navigation, screen readers
- **Compatibility**: browsers, OS, devices, resolutions
- **Reliability / Recovery**: behavior under failure

**By knowledge of internals**
- **Black-box**: no code knowledge; based on requirements/behavior
- **White-box**: based on code structure (coverage)
- **Grey-box**: partial knowledge (e.g., you know the DB schema and API contracts)

### Exercise 5.1
A developer fixes a bug in the "apply coupon" function. Which testing types do you run, and in what order? Justify.

---

## 6. Test Design Techniques (the core skill)

You can't test everything. Techniques help you pick **the smallest set of tests with the highest chance of finding bugs.**

### 6.1 Equivalence Partitioning (EP)
Split inputs into groups where the system should behave the same. Test one value per group.

**Example:** age field accepts 18–65.
- Invalid: < 18 → test `10`
- Valid: 18–65 → test `40`
- Invalid: > 65 → test `80`
- Also: non-numeric (`abc`), empty, negative, decimal (`25.5`)

### 6.2 Boundary Value Analysis (BVA)
Bugs love boundaries. Test at and around each edge.

**Same example (18–65):** `17, 18, 19` and `64, 65, 66`.

### 6.3 Decision Table
For combinations of conditions that lead to different outcomes.

**Example: free shipping rule**: free if total ≥ $100 **or** user is Premium.

| Total ≥ $100 | Premium | Result |
|---|---|---|
| Y | Y | Free |
| Y | N | Free |
| N | Y | Free |
| N | N | Paid |

### 6.4 State Transition
For features with states and events (orders, accounts, tickets).

**Example, Order:** `Created → Paid → Shipped → Delivered`, and `Created/Paid → Cancelled`.
Test valid transitions *and* invalid ones (can you ship a Cancelled order? Pay a Delivered order?).

### 6.5 Pairwise (combinatorial)
When there are many parameters (browser × OS × language × role), test every **pair** of values instead of every combination. Tools: PICT, AllPairs.

### 6.6 Error Guessing
Use experience: empty fields, special characters (`' " < > % &`), emoji, very long strings, leading/trailing spaces, double-click on submit, back button after submit, expired session, timezone changes, leap day (Feb 29).

### Exercise 6.1: EP + BVA
A discount field accepts a percentage from **1 to 50**, integers only. Write the complete list of test values (valid and invalid) with the expected result for each.

### Exercise 6.2: Decision table
Loan approval: approved if **credit score ≥ 700** AND **income ≥ $3,000**. If the score is 600–699 AND income ≥ $5,000, it goes to **manual review**. Otherwise **rejected**. Build the decision table.

### Exercise 6.3: State transition
Draw the states for a **user account**: Registered, Active, Locked (after 3 failed logins), Deactivated. List 6 transitions to test, including 2 invalid ones.

---

## 7. Writing Good Test Cases

### Anatomy
| Field | Purpose |
|---|---|
| **ID** | Unique reference (TC-LOGIN-001) |
| **Title** | Clear, specific, states the intent |
| **Preconditions** | State required before starting |
| **Test data** | Exact inputs |
| **Steps** | Numbered, atomic actions |
| **Expected result** | Observable, verifiable outcome |
| **Priority / Type** | Risk-based ranking; functional, negative, etc. |
| **Traceability** | Link to requirement/story |

### Bad vs good

❌ **Bad**
- Title: *Test login*
- Steps: *Enter data and click login*
- Expected: *Works correctly*

✅ **Good**
- **ID:** TC-LOGIN-003
- **Title:** Login fails with valid email and incorrect password
- **Preconditions:** User `qa.user@test.com` exists and is Active
- **Data:** email `qa.user@test.com`, password `WrongPass!1`
- **Steps:**
  1. Open `/login`
  2. Enter the email and password above
  3. Click **Sign in**
- **Expected:**
  - User remains on `/login`
  - Message "Invalid email or password" is displayed (no hint about which field is wrong)
  - Failed attempt counter increments by 1
  - No session cookie is created

### Rules of thumb
- One test = one objective.
- Independent tests (don't rely on another test's side effects).
- Include **negative** and **edge** cases, not just the happy path.
- Expected results must be objective: someone else must reach the same pass/fail verdict.

### Exercise 7.1
Write **8 test cases (titles only)** for a login page. Make sure at least 4 are negative/edge/security-related.

---

## 8. Defect (Bug) Reporting

### A great bug report contains
1. **Title:** what + where + condition ("Checkout total shows $0.00 when a 100% coupon is applied to a single-item cart")
2. **Environment:** app version/build, browser/OS/device, environment (staging/prod), user role
3. **Preconditions / data**
4. **Steps to reproduce:** numbered, minimal
5. **Expected result**
6. **Actual result**
7. **Evidence:** screenshot, video, logs, HAR file, request/response, console errors
8. **Severity & Priority**
9. **Reproducibility:** always, intermittent (e.g., 3/5)

### Severity vs Priority

| | Definition | Who decides |
|---|---|---|
| **Severity** | Technical impact on the system | QA |
| **Priority** | Urgency to fix from a business view | Product/PO (with QA input) |

| Scenario | Severity | Priority |
|---|---|---|
| Payment fails for all users | Critical | High |
| Typo in the company name on the home page | Low | High (brand image) |
| Crash in a rarely used admin report | High | Low |
| Misaligned icon in an old browser | Low | Low |

### Defect lifecycle
`New → Assigned → In Progress → Fixed → Ready for Retest → Verified → Closed` (or `Reopened` / `Rejected` / `Duplicate` / `Won't Fix`)

### Exercise 8.1
Rewrite this bad report into a good one:

> *"The app is broken when I pay. Please fix ASAP!!!"*

(Invent plausible details: be specific about steps, data, environment.)

---
-> ***IR ATÉ AQUI NO PRIMEIRO CICLO | REVIEW RÁPIDO*** <-
---

## 9. Test Planning, Strategy and Risk

- **Test Strategy**: high-level, long-lived approach (levels, types, tools, automation approach).
- **Test Plan**: specific to a project/release (scope, schedule, resources, risks, entry/exit criteria).

**Entry criteria example:** build deployed to staging, smoke test passed, test data ready.
**Exit criteria example:** 100% of critical tests executed, 0 open critical/high bugs, ≥ 95% pass rate, regression complete.

### Risk-based testing
**Risk = Probability of failure × Impact of failure**

| Feature | Probability | Impact | Risk | Test depth |
|---|---|---|---|---|
| Payment | Medium | Very high | **High** | Deep, automated, security |
| Profile photo upload | Medium | Low | Low–Med | Moderate |
| "About us" page | Low | Low | Low | Light |

### Exercise 9.1
You have **2 days** to test a release of a food-delivery app with: search restaurants, add to cart, payment, order tracking, ratings, and promotional banners. Rank by risk and say what you'd test deeply vs lightly.

---

## 10. Web and API Basics Every QA Must Know

### 10.1 HTTP essentials
**Methods:** `GET` (read), `POST` (create), `PUT` (replace), `PATCH` (partial update), `DELETE` (remove).
**Idempotent:** same request repeated gives the same server state (GET, PUT, DELETE). POST is typically *not*.

**Status codes**

| Code | Meaning | Typical test |
|---|---|---|
| 200 | OK | Successful GET |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid payload |
| 401 | Unauthorized | Missing/invalid token |
| 403 | Forbidden | Valid user, no permission |
| 404 | Not Found | Nonexistent ID |
| 409 | Conflict | Duplicate resource |
| 422 | Unprocessable | Validation error |
| 429 | Too Many Requests | Rate limiting |
| 500 | Server Error | Should never be caused by user input |
| 503 | Service Unavailable | Dependency down |

### 10.2 API test checklist
- ✅ Correct status code and response body (schema, types, required fields)
- ✅ Headers (Content-Type, caching, CORS)
- ✅ Authentication (no token, expired token, wrong role)
- ✅ Authorization (user A can't access user B's data, i.e. **IDOR**)
- ✅ Validation (missing fields, wrong types, too long, special chars)
- ✅ Idempotency and duplicates (double POST)
- ✅ Pagination, filtering, sorting
- ✅ Error messages don't leak internals (stack traces, SQL)
- ✅ Performance (response time under normal load)
- ✅ Data persisted correctly (verify in DB or via GET)

### 10.3 Browser DevTools (non-negotiable skill)
- **Network tab:** inspect requests, status, payload, timing
- **Console:** JS errors
- **Application tab:** cookies, localStorage, session
- **Device toolbar:** responsive testing
- **Throttling:** simulate slow 3G / offline

### Exercise 10.1: API scenario
Endpoint: `POST /api/users` with body `{ "name": "...", "email": "...", "age": 18-120 }`. Responses: 201 on success, 400 on invalid, 409 on duplicate email.
Write **12 test cases** covering positive, negative, boundary, and security.

---

## 11. SQL for Testers

You'll use SQL to **verify data**, **prepare test data**, and **investigate bugs**.

```sql
-- Verify a user was created
SELECT id, email, status, created_at
FROM users
WHERE email = 'qa.user@test.com';

-- Find duplicates (data integrity)
SELECT email, COUNT(*) AS total
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Orders with their customer (JOIN)
SELECT o.id, o.total, u.email
FROM orders o
JOIN users u ON u.id = o.user_id
WHERE o.status = 'PAID'
ORDER BY o.created_at DESC
LIMIT 10;

-- Orphan records (orders pointing to nonexistent users)
SELECT o.id
FROM orders o
LEFT JOIN users u ON u.id = o.user_id
WHERE u.id IS NULL;
```

**Golden rule:** never run `UPDATE`/`DELETE` without a `WHERE` clause, and never on production.

### Exercise 11.1
Given tables `users(id, email, status)` and `orders(id, user_id, total, status, created_at)`, write queries to:
1. Count orders per status
2. List users with **no** orders
3. Find the 5 highest-value PAID orders with the user's email
4. Detect orders where `total <= 0`

---

## 12. Automation Basics

### What to automate
✅ Repetitive, stable, high-value, data-driven, regression, smoke tests, API tests
❌ One-off tests, rapidly changing UI, subjective checks (look & feel), exploratory testing

### Good automation traits
- **Independent** and **deterministic** (same input, same result)
- Fast and parallelizable
- Readable (clear names, small helpers)
- Maintainable (Page Object Model or similar, no copy-paste)
- Reports with useful failure messages

### Flaky tests
Pass sometimes, fail sometimes without code changes. Typical causes:
- Hard-coded sleeps instead of **explicit waits**
- Shared/dirty test data, tests depending on each other
- Unstable environments or third-party dependencies
- Race conditions, timezone/date assumptions

**Fix, don't ignore.** A flaky suite destroys trust.

### Page Object Model (concept)
```
LoginPage
  ├─ locators: emailInput, passwordInput, submitButton
  └─ actions: loginAs(email, password)

Test: loginPage.loginAs("qa@test.com", "Pass123!")
      expect(dashboardPage.isVisible()).toBe(true)
```
If the UI changes, you fix **one** place.

### Common tools
| Area | Examples |
|---|---|
| Web UI | Playwright, Cypress, Selenium |
| API | Postman, REST Assured, Playwright API, Karate |
| Mobile | Appium, Detox |
| Performance | JMeter, k6, Gatling |
| Unit | JUnit, pytest, Jest |
| BDD | Cucumber, Behave (Gherkin: Given/When/Then) |
| Management | Jira, TestRail, Xray, Zephyr |

### Exercise 12.1
You have 300 manual regression cases. Which would you automate **first**? Define 4 selection criteria and give 3 examples from an e-commerce app.

---

## 13. CI/CD and Git Minimum

- **CI** (Continuous Integration): every commit triggers build + automated tests.
- **CD**: automated delivery/deployment to environments.
- QA role: define quality gates (e.g., "merge blocked if smoke tests fail"), maintain the test stage, analyze failures.

**Git essentials:** `clone`, `branch`, `checkout/switch`, `add`, `commit`, `push`, `pull`, `merge`, pull requests, resolving conflicts, reading `git log`/`diff`.

---

## 14. Exploratory Testing

Structured, time-boxed, and documented, **not random clicking.**

**Session charter format:**
> *Explore [area] with [resources/data/tools] to discover [risks/information].*
> Time-box: 60 min.

**Example charter:** *Explore the checkout with expired, invalid, and international cards to discover payment error-handling issues.*

**Heuristic: SFDIPOT**
- **S**tructure, **F**unction, **D**ata, **I**nterfaces, **P**latform, **O**perations, **T**ime

**Other quick prompts:** CRUD (Create/Read/Update/Delete), "What if I do it twice? Out of order? Concurrently? With no network?"

**Take notes:** what you tested, what you saw, bugs, questions, ideas for next sessions.

---

## 15. Real Scenarios to Practice

### Scenario A: E-commerce checkout
*Flow: Cart → Address → Shipping → Payment → Confirmation → Email.*

**Practice tasks:**
1. Identify at least **15 test ideas** covering functional, data, security, and usability.
2. Pick the **5 highest-risk** and justify.
3. Which of them would you automate, and at which level (unit/API/UI)?

*Hints to think about:* coupon stacking, stock running out during checkout, price change mid-session, double-click on "Pay", payment timeout, back button after payment, different currencies/taxes, guest vs logged-in, address with accents/emoji, order email content.

### Scenario B: Bank transfer
*Rules: min $1, max $5,000/day, requires sufficient balance, 2FA above $1,000.*

**Practice tasks:**
1. Apply BVA to the amount and the daily limit.
2. Think about **concurrency**: two simultaneous transfers draining the same balance.
3. What should be **audited/logged**?
4. What happens if the system fails *after* debiting but *before* crediting?

### Scenario C: "It works on my machine"
A user reports: *"Sometimes the app shows an old price after I update it in the admin panel."*

**Practice tasks:**
1. List 6 hypotheses (cache, CDN, replication lag, browser cache, race condition, wrong environment...).
2. For each, say how you'd confirm or rule it out.
3. Write the bug report with what you know and clearly state what you don't.

### Scenario D: Search feature
*Search box for a product catalog, with filters (category, price) and sorting.*

**Practice tasks:**
1. Design tests using EP/BVA for the price filter.
2. Test ideas for the text input: empty, spaces only, 1 char, 500 chars, accents (`café` vs `cafe`), case, SQL/XSS strings, emoji.
3. Pagination edge cases: last page, page=0, page=9999.
4. What non-functional checks matter here (performance with 100k products)?

### Scenario E: Release gone wrong
Production incident: after a release, **5% of orders** are saved without a shipping address.

**Practice tasks:**
1. How could QA have caught it earlier (which test level/type)?
2. What would you add to regression and monitoring?
3. Run a short blameless post-mortem: What happened? Why wasn't it detected? What will change?

---

## 16. Metrics (use with judgment)

| Metric | Meaning | Caution |
|---|---|---|
| Test pass rate | % passed vs executed | Says nothing about test quality |
| Defect density | Defects per size/module | Depends on size definition |
| Defect leakage | Bugs found in prod vs total | Strong indicator of process health |
| Defect removal efficiency | % found before release | Needs good tracking |
| Automation coverage | % of cases automated | Don't chase %, chase value |
| MTTR / escaped defects | Time to fix / bugs reaching users | Great for trends |

*Metrics inform decisions; they are not goals. Beware of "Goodhart's law": when a measure becomes a target, it stops being a good measure.*

---

## 17. Soft Skills That Define Seniors

- **Communication:** clear, factual, non-blaming ("The checkout fails when…" not "Dev broke the checkout").
- **Curiosity & skepticism:** ask "why?" and "how do we know?".
- **Collaboration:** pair with devs, join design/refinement, help write acceptance criteria.
- **Prioritization:** say what you tested, what you didn't, and the risk of not testing.
- **Ownership:** quality is a **team** responsibility; QA enables it.

---

## 18. Answer Key (hints and model answers)

**2.1**: Questions to ask: How does the user identify themselves (email/phone)? Link expiration time? Single-use link? What if the email doesn't exist (security: don't reveal)? Password rules (min length, history, complexity)? Rate limit on requests? Are existing sessions invalidated after reset? What does the email contain, and in which languages? What if the user requests multiple resets?

**5.1**: Retest the coupon bug → sanity on coupon/cart/total calculation → regression on checkout and pricing → smoke on the deploy. Retest first because it validates the fix; regression last because it covers side effects.

**6.1**: Discount 1–50 integer:
`0 (invalid), 1 (valid), 2 (valid), 25 (valid), 49 (valid), 50 (valid), 51 (invalid), -1, 1.5, "abc", empty, "  ", 5 0 (space), 1e1, 999999999999`.
Expected: valid → accepted; invalid → clear validation message, no crash.

**6.2**:
| Score ≥ 700 | Income ≥ 3000 | Score 600–699 | Income ≥ 5000 | Result |
|---|---|---|---|---|
| Y | Y | – | – | Approved |
| Y | N | – | – | Rejected (for the stated rule: check with the business!) |
| N | – | Y | Y | Manual review |
| N | – | Y | N | Rejected |
| N | – | N (<600) | – | Rejected |

*Note: "Y score, low income" isn't specified by the rule. Good QAs find these gaps and ask.*

**6.3**: Valid: Registered→Active (email confirmation), Active→Locked (3 failed logins), Locked→Active (unlock/reset), Active→Deactivated. Invalid: Registered→Locked (can't log in before activation), Deactivated→Locked/Active without reactivation flow.

**7.1** (sample): valid login; wrong password; nonexistent email; empty fields; email with leading/trailing spaces; SQL injection in the email field; account locked after N attempts; password not visible/masked and not in URL or logs; session expires; "Remember me"; case sensitivity of email; Enter key submits; double-click on submit.

**8.1** (model):
**Title:** Payment fails with "Something went wrong" when paying with Visa card ending 4242 on checkout (staging v2.3.1)
**Steps:** 1. Log in as `qa.user@test.com`. 2. Add product SKU-123 to cart. 3. Go to checkout, choose "Credit card". 4. Enter card 4242 4242 4242 4242, exp 12/30, CVV 123. 5. Click **Pay**.
**Expected:** Order confirmation page and order status PAID.
**Actual:** Spinner for ~30s, then toast "Something went wrong". No order created.
**Evidence:** screenshot + HAR; `POST /api/payments` returns 500.
**Env:** Chrome 120 / Windows 11 / staging. **Reproducibility:** 5/5. **Severity:** Critical.

**9.1** (suggested): Payment (high) → Cart → Order tracking → Search → Ratings → Banners (low). Test deeply: payment, cart. Light: banners, ratings.

**10.1** (outline): valid minimal payload (201); all fields valid (201); duplicate email (409); missing name / email / age (400); invalid email format; age 17 / 18 / 120 / 121; age as string; name with 1 and 256+ chars; name with `<script>`; SQL string in email; no/expired auth token (401); wrong role (403); same POST twice quickly (no duplicate); response contains no password/internal IDs; verify DB record.

**11.1**:
```sql
-- 1
SELECT status, COUNT(*) FROM orders GROUP BY status;
-- 2
SELECT u.* FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE o.id IS NULL;
-- 3
SELECT o.id, o.total, u.email FROM orders o JOIN users u ON u.id = o.user_id
WHERE o.status = 'PAID' ORDER BY o.total DESC LIMIT 5;
-- 4
SELECT * FROM orders WHERE total <= 0;
```

**12.1**: Criteria: high business risk, high frequency of execution, stable feature, deterministic outcome. Examples: login, add to cart + price calculation (API-level), checkout happy path with test card.

---

## 19. Self-Assessment Checklist

Mark honestly. If you can't **explain it to a junior in 2 minutes**, review it.

- [ ] I can explain QA vs QC vs Testing
- [ ] I know the STLC phases and my role in Scrum ceremonies
- [ ] I can recite the 7 principles and give an example of each
- [ ] I can distinguish smoke, sanity, regression, and retest
- [ ] I apply EP, BVA, decision tables, and state transitions without a cheat sheet
- [ ] I write test cases another person can execute without asking me
- [ ] I write bug reports with clear steps, evidence, and correct severity
- [ ] I can do risk-based prioritization when time is short
- [ ] I can inspect requests in DevTools and test an API in Postman
- [ ] I know the main HTTP status codes
- [ ] I can write JOINs, GROUP BY, and HAVING queries
- [ ] I know what to automate and why tests become flaky
- [ ] I can run an exploratory session with a charter
- [ ] I understand what CI/CD does and where tests fit

### Common interview questions to rehearse
1. What's the difference between severity and priority? Give examples.
2. How would you test a login page? A vending machine? An elevator?
3. A bug is found in production. What do you do?
4. How do you decide when to stop testing?
5. What would you do if a developer rejects your bug as "not a bug"?
6. How do you handle having too little time to test everything?
7. What makes a test flaky, and how do you fix it?

---

## 20. Suggested Next Steps (going deeper)

1. **API testing in depth:** contract testing (Pact), OpenAPI/Swagger, authentication flows (OAuth2/JWT).
2. **Test automation:** pick one stack (e.g., Playwright + TypeScript or Selenium + Java/Python), build a framework with POM, reporting, and CI.
3. **Performance testing:** k6 or JMeter basics; learn to read percentiles (p95/p99).
4. **Security testing basics:** OWASP Top 10.
5. **Testability & observability:** logs, metrics, tracing, feature flags.
6. **Certification (optional):** ISTQB Foundation Level.
7. **Read:** *Lessons Learned in Software Testing* (Kaner, Bach, Pettichord); *Explore It!* (Elisabeth Hendrickson); *Agile Testing* (Crispin & Gregory).

> **Practice tip:** pick a real public app (an e-commerce site, a to-do app, or a demo like *saucedemo.com* or *the-internet.herokuapp.com*), run a 60-minute exploratory session with a charter, and write 3 bug reports and 10 test cases. Do it weekly.

---

*Good luck. Build the foundation well, and everything deeper becomes easier.*
