# QA Junior Playbook: Senior Advisor + HR Lens

*Companion to `qa-fundamentals.md`. This one is deliberately strict. It tells you what hiring managers actually test, what separates a junior who gets hired and promoted from one who stalls, and gives you drills with grading criteria. Be honest when you grade yourself.*

---

## Part 1: How You Are Evaluated (HR + Hiring Manager View)

### 1.1 What happens to your application

| Stage | Who | What they look for | Typical rejection reason |
|---|---|---|---|
| CV screen (30-60 s) | Recruiter | Keywords, clear impact, proof of practice | Generic CV, "responsible for testing" with no results |
| Phone/HR screen | HR | Communication, motivation, expectations | Can't explain why QA; vague answers; negativity about past jobs |
| Technical interview | Senior QA | Fundamentals, thinking process, scenarios | Memorized definitions, no structure, can't prioritize |
| Practical task | QA lead | Test design quality, bug report quality, attention to detail | Only happy paths, vague bugs, no assumptions stated |
| Culture/manager | Manager | Ownership, collaboration, learning speed | Blames devs, passive, no questions |

### 1.2 The scorecard I use for a junior QA (score each 1-4)

| Competency | 1 (No-hire) | 4 (Strong hire) |
|---|---|---|
| **Fundamentals** | Confuses basic terms | Explains with examples, knows trade-offs |
| **Test thinking** | Tests only the happy path | Covers negative, boundary, state, data, security, and states assumptions |
| **Prioritization** | Treats everything equally | Uses risk and impact to choose |
| **Bug communication** | "It doesn't work" | Reproducible, minimal, evidence attached, severity justified |
| **Technical base** | No SQL, no API, no DevTools | Reads a network trace, writes joins, calls an API |
| **Communication** | Rambling or defensive | Structured, concise, asks clarifying questions |
| **Ownership/learning** | Waits for instructions | Shows self-study, portfolio, asks "why" |

**Hire threshold for a junior:** no 1s, mostly 2-3s, and at least one clear 3-4 in test thinking or bug communication.

### 1.3 Red flags (these end interviews)
- ❌ "QA is just clicking through the app."
- ❌ "Developers are responsible for bugs; I just report them."
- ❌ Says "I'd test everything" (impossible and shows no prioritization).
- ❌ Can't describe a single bug they found in a personal/practice project.
- ❌ Claims tools on the CV they can't discuss (Selenium, SQL, Postman...).
- ❌ Never asks a question about the product, team, or process.
- ❌ Speaks badly of previous teams/managers.
- ❌ Answers "I don't know" and stops. (Better: "I don't know, but here's how I'd find out / my reasoning is...")

### 1.4 Green flags
- ✅ Starts answers by **clarifying context** ("Is this web or mobile? Who are the users? What's the risk?").
- ✅ States **assumptions** and **what was not tested**.
- ✅ Gives **concrete examples** from practice projects.
- ✅ Uses numbers: "found 7 bugs, 2 high severity; wrote 40 cases; automated 12 smoke tests."
- ✅ Admits gaps honestly and shows the learning plan.

---

## Part 2: Non-Negotiable Knowledge Checklist

If you cannot answer **all** of these out loud, without notes, you're not interview-ready. Test yourself weekly.

1. Difference between QA, QC, and testing.
2. Verification vs validation. (*Are we building the product right?* vs *Are we building the right product?*)
3. The 7 principles, each with an example.
4. Smoke vs sanity vs regression vs retest.
5. Severity vs priority with 4 examples covering all combinations.
6. EP, BVA, decision table, and state transition, applied live on a field.
7. Anatomy of a test case and a bug report.
8. Test pyramid and why UI-heavy automation is a problem.
9. HTTP methods, idempotency, and status codes (200/201/204/400/401/403/404/409/422/500).
10. 401 vs 403. Authentication vs authorization.
11. `INNER JOIN` vs `LEFT JOIN`; `WHERE` vs `HAVING`.
12. What a flaky test is and 3 causes.
13. What CI does and where your tests run.
14. How you decide when to stop testing.
15. How to give a go/no-go recommendation.

---

## Part 3: Interview Questions with Model Answers

> **How to answer:** structure = **Short answer → Example → Trade-off/risk.** Keep it to 60-90 seconds.

### 3.1 Fundamentals

**Q1. What is the difference between QA and testing?**
Testing is an activity: executing the software to find information about quality. QA is broader and preventive: it covers the processes that reduce defects (reviewing requirements, defining acceptance criteria, improving the workflow). A tester finds a bug in checkout; QA asks why the requirement was ambiguous and how to prevent it next time.

**Q2. Verification vs validation?**
Verification checks we built it correctly against specs (reviews, static analysis, tests vs requirements). Validation checks we built the right thing for users (UAT, usability, real-world use). A feature can pass verification perfectly and still fail validation if the requirement itself was wrong.

**Q3. What is the difference between severity and priority? Give an example where severity is low and priority is high.**
Severity is technical impact; priority is business urgency. Example: a typo in the company name on the home page just before a marketing launch is low severity (no functional impact) but high priority (brand damage). The inverse: a crash in a rarely used admin report is high severity, low priority.

**Q4. Smoke vs sanity?**
Smoke is a broad, shallow check that the build is stable enough to test (app starts, login works, core pages load). Sanity is narrow and deep on a specific area after a change or fix. Smoke gates the whole test effort; sanity validates a specific fix.

**Q5. Regression vs retest?**
Retest confirms the exact failed scenario now passes after a fix. Regression confirms that other previously working functionality wasn't broken by the change.

**Q6. Why is exhaustive testing impossible, and what do you do instead?**
The number of input combinations, paths, and environments is effectively infinite. Instead I use risk-based prioritization and design techniques (EP, BVA, decision tables) to maximize defect detection with the fewest tests.

**Q7. What is the test pyramid?**
A model recommending many fast unit tests, fewer integration/API tests, and very few UI end-to-end tests. UI tests are slow, brittle, and costly to maintain, so push validation as low in the stack as possible.

**Q8. What is a test oracle?**
The mechanism that tells you whether the result is correct: requirements, specs, previous versions, a comparable product, domain expertise, or a calculation. If you have no oracle, you can't truly say pass or fail. You can only say "suspicious," and you need to ask.

**Q9. What is the difference between functional and non-functional testing?**
Functional: *what* the system does (login works). Non-functional: *how well* (login under 2 s with 1,000 concurrent users, accessible by keyboard, secure against brute force).

**Q10. When should testing start?**
As early as requirements. Reviewing stories, finding ambiguities, and defining acceptance criteria cost almost nothing compared with fixing a defect found in production.

### 3.2 Test Design

**Q11. A field accepts values from 1 to 100. What do you test?**
- Clarify first: integers only? Decimals? Is empty allowed? Is it required?
- **EP:** below range, in range, above range, non-numeric, empty.
- **BVA:** `0, 1, 2, 99, 100, 101`.
- **Extras:** `-1`, `1.5`, `"abc"`, `" "`, `1e2`, `010`, extremely large numbers, paste, special characters, copy/paste with spaces.
- **Behavior:** validation message clarity, whether the form keeps other inputs, server-side validation also enforced (not only client-side).

**Q12. How would you test a login page?**
Structure my answer by category:
- *Functional:* valid login, wrong password, nonexistent user, empty fields, "remember me," logout, forgot password link.
- *Validation:* email format, leading/trailing spaces, case sensitivity, max length.
- *Security:* generic error message (no user enumeration), lockout/rate limit, password masked, HTTPS, SQL/XSS strings, session fixation, session timeout, no credentials in URL or logs.
- *Usability/accessibility:* Enter key submits, tab order, labels for screen readers, password manager compatibility.
- *Compatibility:* browsers and mobile.
- *Non-functional:* response time, behavior under repeated attempts.

**Q13. How would you test an elevator? A vending machine? A pen?**
They're testing **structure, not the answer.** Clarify the context and users, then go through: functions (normal flow), inputs and boundaries (weight limit, exact change), states (door open/moving/emergency), failures (power loss, stuck door), safety, usability, and environment. Always close with "I'd prioritize by risk: safety first."

**Q14. Explain boundary value analysis with a real example.**
A shipping discount applies for orders of $100 or more. I test `$99.99`, `$100.00`, `$100.01`. The bug is typically `>` implemented where `>=` was intended, and only the boundary test reveals it.

**Q15. What is a decision table and when do you use it?**
A matrix of conditions and the resulting actions, used when rules combine (e.g., loan approval by score and income). It ensures all combinations are considered and exposes **gaps in requirements** where no rule is defined.

**Q16. What is state transition testing?**
Testing valid and invalid moves between states (Order: Created → Paid → Shipped → Delivered). The invalid transitions are the valuable ones: can I ship an unpaid order? Cancel a delivered one?

**Q17. How do you design test data?**
Cover valid, invalid, boundary, and special data (accents, emoji, long text, nulls). Keep data **isolated and repeatable** (created by the test, cleaned up after). Never use real personal data. Mask or generate synthetic data.

### 3.3 Bugs and Communication

**Q18. A developer says "it's not a bug." What do you do?**
1. Re-check my steps, environment, and the requirement. Am I wrong?
2. Show evidence (video, logs, requirement reference).
3. If the requirement is ambiguous, escalate to the Product Owner for a decision. It's the PO's call, not mine or the dev's.
4. Keep it factual and about the product, never personal.
5. If it's deemed intended behavior, I document it (and consider whether usability is still a concern).

**Q19. You found a critical bug one hour before release. What do you do?**
- Verify and reproduce quickly; collect evidence.
- Assess impact (who/how many users, data loss, workaround?).
- **Immediately inform** the PO/lead; don't sit on it.
- Present options: block release, fix now, release with mitigation (feature flag, rollback plan), and the risk of each.
- Decision belongs to the business; my job is clear, honest information.

**Q20. You can't reproduce a bug a user reported. What now?**
Collect more info: exact steps, account/ID, timestamp, device/browser/version, region, data state. Check logs/monitoring for that timestamp. Try the same environment and data. Look for intermittent causes (race conditions, cache, timezones, feature flags). If still not reproducible, document what was tried, keep it open with "needs more info," and propose adding logging.

**Q21. How do you write a good bug report?**
Specific title, environment, preconditions, minimal numbered steps, expected vs actual, evidence, reproducibility rate, severity with justification. Someone who has never seen the feature must reproduce it in under 2 minutes.

**Q22. How do you decide when to stop testing?**
There's no absolute "done," only "enough for the risk." I use exit criteria: critical tests executed, no open critical/high defects, regression passed, remaining risks documented and accepted by stakeholders, and diminishing defect discovery rate.

**Q23. How do you handle too little time?**
Re-prioritize by risk: core business flows and recent changes first, then areas with defect history. Communicate openly what **won't** be tested and the associated risk. Ask for scope reduction or more time. Never quietly cut corners.

### 3.4 Technical

**Q24. 401 vs 403?**
401: not authenticated (missing/invalid credentials). 403: authenticated but not allowed. A logged-in regular user calling an admin endpoint should get 403.

**Q25. PUT vs PATCH vs POST?**
POST creates (not idempotent: two calls may create two records). PUT replaces the entire resource (idempotent). PATCH partially updates.

**Q26. What is idempotency and why does a QA care?**
Repeating the same request yields the same server state. It matters for retries and double-clicks. For instance, "Pay" clicked twice must not charge twice. QA tests it by sending duplicates.

**Q27. How do you test an API without a UI?**
Using Postman/curl/automation: check status codes, schema, headers, validation, auth, authorization, error handling, idempotency, pagination, and persistence (query DB or GET afterward). Also test contracts: a field removed or renamed breaks consumers.

**Q28. What is IDOR and how do you test it?**
Insecure Direct Object Reference: accessing another user's data by changing an ID. Test: log in as user A, call `GET /orders/{id of user B}`. Expected: 403/404. If you get the data, it's a critical security bug.

**Q29. `WHERE` vs `HAVING`?**
`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.

**Q30. `INNER JOIN` vs `LEFT JOIN`?**
INNER returns only matching rows. LEFT returns all rows from the left table, with NULLs where there's no match, useful for finding orphans or "users without orders."

**Q31. What is a flaky test and how do you handle it?**
A test that passes/fails intermittently without code changes. Causes: fixed sleeps, shared data, order dependency, unstable environment, async timing. Fix: explicit waits, isolated data, deterministic setup, quarantine while fixing. A flaky suite is worse than none because people stop trusting it.

**Q32. What should NOT be automated?**
One-off tests, rapidly changing UI, subjective checks (aesthetics), and exploratory testing. Also tests whose maintenance cost exceeds their value.

**Q33. What's the Page Object Model?**
A design pattern that encapsulates page locators and actions in classes so tests read as business steps and UI changes are fixed in one place.

**Q34. What does a browser's Network tab help you find?**
Failed requests, wrong status codes, slow endpoints, payload sent vs expected, headers/cookies, and whether the UI bug is frontend (bad rendering) or backend (bad data).

**Q35. What is CI/CD and what's QA's role?**
CI: every commit triggers build + tests. CD: automated delivery. QA defines quality gates, maintains the automated suites in the pipeline, analyzes failures, and monitors flakiness.

### 3.5 Behavioral (use STAR: Situation, Task, Action, Result)

**Q36. Tell me about a bug you're proud of finding.**
*Weak:* "I found a lot of bugs." *Strong:* "In my practice project (an e-commerce demo), applying a 100% coupon produced a negative total (Situation). I was testing discount boundaries (Task). I tried 99%, 100%, 101% and found that at 100% the total went to -$0.01 due to rounding (Action). I reported it with steps, screenshots, and the API response and suggested adding a minimum total of zero. It got fixed in the next build (Result)." Prepare **3 stories** like this.

**Q37. Tell me about a conflict with a developer or teammate.**
Show maturity: focused on the problem, listened, shared evidence, aligned on the goal (quality), and followed up. No blame.

**Q38. What do you do when requirements are unclear?**
Ask early. I list questions, check the existing docs or similar features, and clarify with the PO/BA. I document the assumptions I make and share them so they're visible.

**Q39. Tell me about a mistake you made.**
Choose a **real, small mistake**, show what you learned and the process you changed (e.g., "I missed a regression because I didn't check related flows. Now I keep a checklist of impacted areas per change").

**Q40. Why QA? Where do you see yourself in 2-3 years?**
Tie it to genuine interests: quality mindset, curiosity, protecting users. Growth paths: automation/SDET, performance, security, QA lead, or product-quality roles. Mention a **concrete learning plan.**

**Q41. Questions YOU should ask the interviewer (always ask 2-3):**
- How is quality owned in this team? How do devs and QA collaborate?
- What does the release process look like? How often do you release?
- What's the ratio of manual to automated testing, and the plans for the next year?
- How will success be measured in my first 90 days?
- What are the biggest quality challenges right now?

---

## Part 4: Practical Exercises with Grading Rubrics

Do each one **timed**, write it down, then grade yourself with the rubric. Ideally ask a peer or mentor to review.

### Exercise A: Requirement Review (30 min)
**Requirement:**
> *"Users can book a meeting room. A room can be booked for up to 2 hours. Users can cancel before the meeting starts. Managers can book for others."*

**Tasks:**
1. List **at least 15 ambiguities/questions.**
2. Write acceptance criteria in Given/When/Then for 4 scenarios.
3. Identify 5 risks.

**Rubric (20 pts):**
| Criterion | Pts |
|---|---|
| Finds ambiguities on time zones, overlap/double-booking, recurring bookings, past dates, cancellation deadline, permissions, notifications | 6 |
| Acceptance criteria are testable and measurable | 5 |
| Identifies concurrency risk (two users book the same slot) | 3 |
| Identifies role/permission risks (manager booking on behalf) | 3 |
| Clear, concise writing | 3 |

*Sample Gherkin:*
```gherkin
Scenario: Booking exceeding the maximum duration is rejected
  Given I am logged in as a regular employee
  And room "A1" is available tomorrow from 09:00 to 12:00
  When I try to book room "A1" tomorrow from 09:00 to 11:30
  Then the booking is not created
  And I see the message "Maximum booking duration is 2 hours"
```

### Exercise B: Test Case Design Under Pressure (45 min)
**Feature:** A **password creation** field. Rules: 8-20 characters, at least 1 uppercase, 1 number, 1 special character from `!@#$%`, no spaces.

**Tasks:**
1. Build a table of **at least 20 test cases** (input, expected result, technique used).
2. Mark the 5 you'd automate and justify.

**Rubric (25 pts):**
| Criterion | Pts |
|---|---|
| BVA on length (7, 8, 9, 19, 20, 21) | 5 |
| Each rule violated individually (isolates failures) | 5 |
| Combination failures (multiple rules broken) | 3 |
| Special inputs (spaces, unicode, emoji, other special characters like `*` or `_`, SQL/XSS) | 4 |
| Notes on UI behavior (error message clarity, show/hide password, paste, strength meter) | 3 |
| Notes on security (not logged, not in URL, hashed storage: ask the question) | 3 |
| Justified automation choices | 2 |

**Model starter table:**
| # | Input | Expected | Technique |
|---|---|---|---|
| 1 | `Abcdef1!` (8 chars) | Accepted | BVA lower valid |
| 2 | `Abcde1!` (7 chars) | Rejected: min length | BVA lower invalid |
| 3 | `Abcdefghijklmnop1!@#` (20) | Accepted | BVA upper valid |
| 4 | 21 chars | Rejected | BVA upper invalid |
| 5 | `abcdefg1!` | Rejected: no uppercase | EP/rule isolation |
| 6 | `Abcdefgh!` | Rejected: no number | rule isolation |
| 7 | `Abcdefg1` | Rejected: no special | rule isolation |
| 8 | `Abcde fg1!` | Rejected: space | rule isolation |
| 9 | `Abcdefg1*` | Rejected or accepted? **Ask: `*` isn't in the allowed list** | Gap in requirement |

### Exercise C: Bug Hunt on a Real App (60 min)
**App:** https://www.saucedemo.com (public QA practice site) or https://the-internet.herokuapp.com.

**Tasks:**
1. Write a **charter** (time-boxed).
2. Take notes while exploring.
3. Report **at least 3 bugs/observations** in full format, plus **5 questions** for the "product owner."

**Rubric (30 pts):**
| Criterion | Pts |
|---|---|
| Charter is specific (area, resources, risk) | 4 |
| Notes show a logical path and variety (different users, data, flows) | 6 |
| Each bug: minimal reproducible steps | 6 |
| Each bug: expected vs actual with reference | 4 |
| Evidence attached | 4 |
| Severity/priority justified | 3 |
| Questions show product thinking | 3 |

*Tip: seeded demo users like `problem_user` and `performance_glitch_user` on saucedemo are designed to misbehave. Compare their behavior against `standard_user`.*

### Exercise D: API Testing with Postman/curl (60 min)
**API:** https://reqres.in or https://jsonplaceholder.typicode.com (public).

**Tasks:**
1. Create a collection with **at least 10 requests** (GET list, GET by ID, POST, PUT, PATCH, DELETE, invalid ID, invalid payload...).
2. Add automated assertions in Postman.
3. Document 2 findings (e.g., a public mock API may return 201 but not persist data; that's a valid observation).

**Sample Postman test script:**
```javascript
pm.test("Status is 201", () => pm.response.to.have.status(201));

pm.test("Response time under 800 ms", () => {
  pm.expect(pm.response.responseTime).to.be.below(800);
});

pm.test("Body has expected fields", () => {
  const body = pm.response.json();
  pm.expect(body).to.have.property("id");
  pm.expect(body.name).to.eql("QA Tester");
});
```

**Rubric (25 pts):** Method coverage (5) • Negative cases (5) • Assertions beyond status code: schema, fields, headers, time (6) • Variables/environments used (3) • Findings documented (3) • Collection organized and named clearly (3).

### Exercise E: SQL Drill (30 min)
**Schema:**
```
customers(id, name, email, created_at)
orders(id, customer_id, total, status, created_at)
order_items(id, order_id, product_id, quantity, unit_price)
products(id, name, price, stock)
```

Write queries for:
1. Total revenue of PAID orders per month.
2. Customers who placed **more than 3** orders.
3. Customers who **never** ordered.
4. Orders whose `total` ≠ sum of `quantity * unit_price` of their items (**data integrity check**).
5. Products with negative stock.
6. Duplicate customer emails.
7. The latest order per customer.

**Model answers (4 and 7):**
```sql
-- 4: integrity check
SELECT o.id, o.total, SUM(oi.quantity * oi.unit_price) AS calculated
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id, o.total
HAVING o.total <> SUM(oi.quantity * oi.unit_price);

-- 7: latest order per customer
SELECT o.*
FROM orders o
WHERE o.created_at = (
  SELECT MAX(created_at) FROM orders WHERE customer_id = o.customer_id
);
```
**Rubric (21 pts):** 3 pts per correct query. Deduct if there is no consideration for NULLs, or for `WHERE`/`HAVING` misuse.

### Exercise F: First Automation (2-3 hours)
Automate **5 tests** for saucedemo.com with **Playwright** (or Selenium/Cypress): valid login, invalid login, add to cart, remove from cart, complete checkout.

**Minimal Playwright example (TypeScript):**
```typescript
import { test, expect } from '@playwright/test';

test('standard user can log in', async ({ page }) => {
  await page.goto('https://www.saucedemo.com');
  await page.fill('[data-test="username"]', 'standard_user');
  await page.fill('[data-test="password"]', 'secret_sauce');
  await page.click('[data-test="login-button"]');
  await expect(page).toHaveURL(/inventory/);
  await expect(page.locator('.inventory_item')).toHaveCount(6);
});

test('locked-out user sees an error', async ({ page }) => {
  await page.goto('https://www.saucedemo.com');
  await page.fill('[data-test="username"]', 'locked_out_user');
  await page.fill('[data-test="password"]', 'secret_sauce');
  await page.click('[data-test="login-button"]');
  await expect(page.locator('[data-test="error"]')).toContainText('locked out');
});
```

**Rubric (25 pts):** Tests are independent (5) • No fixed sleeps, uses auto-wait/explicit waits (5) • Stable locators (`data-test`, not brittle XPath) (4) • Meaningful assertions, not only "page loaded" (4) • Page Object or helper refactor (4) • README + runs from a clean clone (3).

### Exercise G: Prioritization Under Constraints (20 min)
You have **3 hours** and a release candidate of a **ride-hailing app** with: request ride, driver matching, fare calculation, payment, trip history, in-app chat, promotions, profile edit, ratings.

**Tasks:**
1. Build a risk table (probability × impact).
2. Allocate the 3 hours across features.
3. State what you **won't** test and the risk of that.
4. Write a 5-line status message for the manager.

**Rubric (15 pts):** Risk logic is explicit (5) • Time allocation is realistic and defensible (4) • Explicitly communicates excluded areas and risk (4) • Message is clear and actionable (2).

**Model status message:**
> *Status at 3h: Ride request, matching, fare, and payment tested (2 high-severity open: fare ignores surge in a nearby-zone edge case, payment retry creates a duplicate charge). Trip history and profile smoke-tested only. Chat, promotions, and ratings NOT tested. Recommendation: do not release until the duplicate charge is fixed and retested; the remaining areas are low risk but unverified.*

---

## Part 5: Practices That Separate Good Juniors from Great Ones

### 5.1 Daily (30-60 min)
- Test something every day: an app you use, a demo site, a new feature in your own work.
- Write **one** bug report or test idea, even if small.
- Read one article/post from a QA community (Ministry of Testing, Test Guild, Martin Fowler's blog, Google Testing Blog).

### 5.2 Weekly
- One timed exercise from Part 4.
- One mock interview (record yourself and review).
- Review your notes: "What did I miss? What would have found it?"

### 5.3 Habits of a trusted QA
1. **Reproduce before reporting.** Try to reproduce 2-3 times and in a clean state.
2. **Isolate before escalating.** Is it frontend, backend, data, or environment?
3. **Verify the fix and its neighbors.** Retest + a quick regression of related flows.
4. **Keep a personal checklist** of recurring bug types (e.g., boundaries, empty states, permission checks, timezones).
5. **Always note assumptions** in tests and reports.
6. **Learn the business domain.** The best bugs come from understanding user intent, not from a technique.
7. **Be early, not late.** Join refinement. Questions there cost nothing.
8. **Never hide bad news.** Raise it fast, with facts and options.

### 5.4 Common Junior Mistakes (and fixes)

| Mistake | Why it hurts | Fix |
|---|---|---|
| Only testing the happy path | Real users and attackers don't follow it | Force 50% negative/edge cases |
| Vague bug titles | Slows triage; may be ignored | "[Area] What fails when Condition" |
| Reporting symptoms as multiple bugs | Duplicates, noise | Find root-cause patterns; link issues |
| Not reading the requirement first | Testing wrong behavior | Review acceptance criteria before executing |
| Overtrusting automation results | False confidence | Check that tests can fail (mutate/negative) |
| Automating bad manual tests | Faster garbage | Design first, automate second |
| Testing only in your own environment | "Works on my machine" | Test across browsers/data/roles |
| No evidence | Not reproducible | Screenshot/video/log/HAR every time |
| Arguing instead of presenting facts | Damages trust | Evidence → impact → options |
| Stopping learning after getting the job | Stagnation | 30-60 min per day, one skill per quarter |

---

## Part 6: CV, Portfolio, and LinkedIn

### 6.1 CV rules
- 1 page. Reverse chronological. No photo/age/ID numbers unless the local market expects them.
- **Summary (3 lines):** role + core skills + differentiator.
- **Skills section** only with things you can defend in an interview.
- **Impact bullets** (action + what + result), not duties.

❌ *"Responsible for testing the application."*
✅ *"Designed and executed 120 manual test cases for an e-commerce checkout (practice project); found 14 defects including 2 high-severity pricing bugs."*
✅ *"Automated 15 regression tests with Playwright, cutting regression time from 40 to 8 minutes."*
✅ *"Validated REST endpoints in Postman (40+ assertions), identifying an IDOR in `/orders/{id}`."*

### 6.2 Portfolio (this is your biggest advantage as a junior)
Create a public GitHub repo (`qa-portfolio`) with:
1. **Test plan + 30 test cases** for a public demo app.
2. **3 well-written bug reports** (as markdown or exported from a tracker).
3. **Postman collection** with assertions + README.
4. **Automation project** (Playwright/Selenium) running in **GitHub Actions** (CI badge visible).
5. **SQL exercises** file with the queries and explanations.
6. **A "lessons learned" note**, which shows reflection.

Clear README, runnable instructions, tidy structure. Recruiters and seniors *will* click it.

### 6.3 LinkedIn
- Headline: `QA Analyst | Manual & API Testing | SQL | Playwright | Test Design` (not "Seeking opportunities").
- Post short learnings weekly (e.g., "3 boundary bugs I found this week"). It builds credibility.

---

## Part 7: Mock Interview Simulation (do this out loud)

Set a timer. Answer each in **≤ 90 seconds.** Record yourself.

**Round 1: Warm-up (HR style)**
1. Tell me about yourself in 2 minutes, with a QA focus.
2. Why did you choose QA?
3. What are your strengths and 1 real weakness (with your improvement plan)?
4. What salary expectation or growth do you have, and why? *(Research the market and give a reasoned range.)*

**Round 2: Technical**
5. Explain the test pyramid.
6. Severity vs priority with examples.
7. Test a login page (structured).
8. 401 vs 403.
9. Write a LEFT JOIN query to find customers without orders.
10. What makes a test flaky?

**Round 3: Scenario**
11. "It's Friday 5 PM, release is at 6 PM. You found a high-severity bug." What do you do?
12. "The developer says it works on their machine." What do you do?
13. "Requirements say only: 'The user can upload a profile picture.'" What questions do you ask?
14. "You have 2 hours to test a major feature." How do you plan?

**Round 4: Behavioral**
15. Conflict story (STAR).
16. A mistake you made and what changed.
17. A time you learned something fast.

### Self-grading sheet

| Answer quality | Score |
|---|---|
| Wrong or "I don't know" with no reasoning | 0 |
| Correct definition, no example | 1 |
| Correct + example | 2 |
| Correct + example + trade-off/risk + structured | 3 |

**Interpretation (17 questions, max 51):**
- **< 25:** Fundamentals gap. Repeat Part 2 and the `qa-fundamentals.md` review.
- **25-38:** Interview-capable. Polish structure and examples.
- **39+:** Strong. Focus on portfolio and deepening (automation/API/performance).

---

## Part 8: 12-Week Plan to Consolidate and Advance

| Weeks | Focus | Deliverable |
|---|---|---|
| 1-2 | Fundamentals, principles, techniques | Redo all exercises in `qa-fundamentals.md`; flashcards for Part 2 |
| 3-4 | Test case + bug report quality | Exercises A, B, C; 3 polished bug reports |
| 5-6 | API + DevTools + HTTP | Exercise D; Postman collection on GitHub |
| 7 | SQL | Exercise E; 20 queries documented |
| 8-10 | Automation | Exercise F; Playwright suite + CI pipeline |
| 11 | Exploratory + risk-based planning | Exercise G; 2 exploratory session reports |
| 12 | Interview prep | Full mock interview x2; CV + portfolio finalized |

**Gate rule:** do not advance to the next block until you can **explain and demonstrate** the current one without notes.

---

## Part 9: Rapid-Fire Review (answer in one sentence each)

1. What does a test oracle provide? *(The expected/correct result reference.)*
2. Which bugs does BVA target? *(Off-by-one/comparison errors at limits.)*
3. What is the pesticide paradox? *(Repeating the same tests stops finding new bugs.)*
4. Why do defects cluster? *(Complexity, change frequency, and developer assumptions concentrate in certain modules.)*
5. Why test negative cases? *(Real users and attackers produce invalid input; this is where systems fail.)*
6. What proves a fix works? *(Retest of the failing scenario + regression of related areas.)*
7. What is a quality gate? *(An automated/process criterion that blocks progress if unmet.)*
8. What's a race condition? *(Outcome depends on timing/order of concurrent operations.)*
9. What's the difference between a mock and a stub? *(Stub returns canned data; mock also verifies interactions/calls.)*
10. What is a feature flag, and how does it affect testing? *(Toggle that enables/disables a feature at runtime; you must test both states and combinations.)*
11. What is shift-left? *(Moving quality activities earlier in the lifecycle.)*
12. What is shift-right? *(Testing/monitoring in production: observability, canary releases, A/B tests.)*
13. What is test coverage and why is 100% misleading? *(Measures what code/requirements were exercised, not whether assertions are meaningful.)*
14. What's an escaped defect? *(A defect that reached production.)*
15. What's the first thing you do when a test fails in CI? *(Determine whether it's a product bug, test bug, data/env issue, or flakiness, with evidence, before re-running blindly.)*

---

## Final Advisor Note

The market isn't looking for juniors who know the most definitions. It rewards juniors who **think in risk, communicate with precision, show proof of practice, and learn fast.** Every exercise in this document produces proof you can show. Do the work, keep the evidence, and talk about it with clarity.
