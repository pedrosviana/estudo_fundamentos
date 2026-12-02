# Fundamentals Mastery Program

*A 9-week practice plan for QA fundamentals, test design techniques, and agile test planning. Pace: 30 minutes on weekdays and 90 minutes on Saturday.*

This program has three phases that follow your list, but the techniques phase gets the most time because it is the core of the craft.

## How every topic works

Each topic goes through the same five steps. Reading alone won't make you a master. Producing and getting corrected will.

1. **Explain from memory.** Write the concept in your own words without looking at the book, then compare.
2. **Drill.** Solve small, closed problems with a known right answer.
3. **Apply.** Use the technique on a real or realistic feature.
4. **Challenge.** Try something harder, where you have to make judgment calls.
5. **Teach.** Turn what you learned into a short post or note. If you can't explain it simply, you don't own it yet.

Keep a **mistake journal**: every time you get something wrong, write what you thought, what was right, and why you got it wrong. Review it every Friday. It will probably teach you more than the book.

You can also use an LLM as a sparring partner. Ask it to generate problems, grade your answers and play a strict reviewer. Always check its answers against the book, because LLMs make mistakes with boundary values and decision table logic, and catching those errors is good practice in itself.

## Phase 1: Testing fundamentals (weeks 1 and 2)

### Exercise 1.1: Concepts from memory

Write one paragraph each, with an example from your own work, on:

- error, defect and failure
- testing, QA and QC
- verification and validation
- the seven testing principles. For each principle, find a real situation where you saw it or violated it. Defect clustering and the pesticide paradox are easy to link to experience.

### Exercise 1.2: Levels and types matrix

Take a feature you know well, such as login, checkout or a transfer. Build a table with rows for the test levels (component, integration, system, acceptance) and write at least one concrete test idea for each. Then add the test types: functional, non-functional (performance, security, usability), structural and change-related (confirmation and regression). Empty cells show your gaps.

### Exercise 1.3: Static testing

Take a requirement or user story, either from work (anonymized) or from public API documentation. Review it and list every ambiguity, missing case, contradiction and untestable statement. Aim for at least 10 findings. Defects found before coding are the cheapest ones, and interviewers like to hear that you know it.

### Exercise 1.4: Defect lifecycle and reports

- Draw the lifecycle (new, assigned, in progress, fixed, retest, closed, reopened, rejected, duplicate, deferred) and explain what triggers each transition and who owns it.
- Take six scenarios, for example "typo on the home page", "crash on payment for 1% of users", and "wrong tax calculation in a rarely used region". Assign severity and priority and defend your choice. Severity and priority are often confused, so practice until the difference feels natural.
- Write five bug reports for a practice site such as saucedemo.com or the-internet.herokuapp.com. Include a clear title, environment, steps, expected result, actual result and evidence.
- Rewrite a deliberately bad bug report (for example, "Login doesn't work") into a good one.

**Checkpoint:** you've finished this phase when you can explain each concept in two minutes without notes, and your bug reports could be reproduced by a stranger.

## Phase 2: Test design techniques (weeks 3 to 6)

For each technique, do the rule, the drill, the application and the challenge. Don't move on until the drill is correct.

### Equivalence partitioning (week 3, first half)

**Drill.** A ticket system prices by age: 0 to 2 free, 3 to 12 child, 13 to 64 adult, 65 and over senior. Ages must be whole numbers. Identify all valid and invalid partitions (negative, decimal, non-numeric, empty, absurdly large). Write the minimum test set that covers every partition at least once.

**Apply.** Pick a form from a real application. Find the partitions for each field, then combine them into a test set without testing every combination.

**Challenge.** Partition something that isn't a number: file upload by type, a password by character classes, or a country dropdown by shipping rules. Explain how you decided what counts as "equivalent".

### Boundary value analysis (week 3, second half)

**Drill.** Take the same ticket system. Write boundary values using both the two-value and the three-value approach, and notice how many extra tests the three-value approach gives you and when it is worth them.

**Apply.** Find boundaries that aren't numeric: text length limits, date ranges (month end, leap years), file sizes, list quantities, API page sizes.

**Challenge (mutation test).** Write a ten-line Python function, such as `is_eligible(age)`, that returns true for ages 18 to 65. Design your tests from the technique. Then deliberately create bugs: change `>=` to `>`, `<=` to `<`, and 65 to 66. Run your tests against each version. If any bug survives, your tests have a gap. This exercise connects directly to your future automation work.

### Decision tables (week 4, first half)

**Drill.** A shop gives free shipping if the customer is a member, or if the order is above 100, but never on restricted items. Build the full table with every combination of conditions, then collapse the rules that lead to the same result. Check for impossible combinations and contradictions.

**Apply.** Pick a business rule from your own work, such as discounts, permissions or approval flows, and model it. Real rules often hide missing cases.

**Challenge.** Take a vague requirement and use a decision table to find questions for the product owner. This is where the technique becomes a real tool, because the table exposes what nobody specified.

### State transition testing (week 4, second half)

**Drill.** An account locks after three failed logins and unlocks after a reset. Draw the state diagram and the state table, including invalid transitions, such as trying to reset an account that isn't locked. Write tests for every valid transition and for the invalid ones.

**Apply.** Model an order lifecycle (created, paid, shipped, delivered, cancelled, refunded) and find out what should happen if someone tries to cancel a delivered order.

**Challenge.** Compare 0-switch coverage (single transitions) with 1-switch coverage (sequences of two). Decide where the extra effort is justified.

### Complementary techniques (week 5, first half)

Spend one week going through these more lightly:

- **Use case and scenario testing:** write end-to-end scenarios from a user goal.
- **Error guessing:** write down 15 things that usually go wrong (empty values, special characters, double clicks, session timeouts, concurrency) and apply them to a feature.
- **Exploratory testing:** do two 45-minute sessions on a practice app, each with a written charter ("Explore the checkout with invalid payment data to find validation issues"), and take notes on what you tried and found.
- **Pairwise testing:** understand the idea and try a free tool to generate combinations.

### Writing good test cases (week 5, second half)

**Rules for a good test case.** It has a clear purpose, a precondition, specific data, steps, one verifiable expected result, independence from other tests, and traceability to a requirement.

**Exercise.** Take five poor test cases (vague steps, several verifications in one, missing data) and rewrite them. Then ask an LLM to review your rewritten tests as a strict senior QA and compare its comments with your own judgment.

### Phase 2 capstone (week 6)

Choose one feature, such as password reset, money transfer or a booking flow. Apply all four core techniques and deliver a suite of about 25 test cases in a table with these columns: ID, requirement, technique used, precondition, data, steps, expected result and priority. Then answer in writing: which technique found the most important tests, which tests overlapped, and what you would cut under time pressure.

**Interview drill.** Practice aloud, 10 minutes each, with a timer: "How would you test a login page?", "an elevator?", "a search field?" Structure the answer: clarify requirements, name the techniques you would use, give examples, and describe risks.

**Checkpoint:** you've mastered this phase when you can take a fresh requirement and, in 20 minutes, justify a test set by naming the technique behind each test.

## Phase 3: Agile and test planning (weeks 7 to 9)

### Agile and testing in teams (week 7)

- Explain Scrum's roles, events and artifacts, then describe where testing happens in each.
- Take three user stories, check them against INVEST (independent, negotiable, valuable, estimable, small, testable), and improve them.
- Write acceptance criteria in Given/When/Then format for each one.
- Simulate a **Three Amigos** session: write the questions that product, development and testing should discuss before coding.
- Classify your own past testing activities using the agile testing quadrants, and draw the test pyramid for a system you know. Where is yours heavy, and where is it thin?
- Define a Definition of Ready and a Definition of Done that include testing.

### Test planning and strategy (week 8)

- **Risk-based testing.** List 10 features of a system. Score each for likelihood of failure and business impact, build a risk matrix, and decide the test depth for each area.
- **Strategy vs plan.** Write down the difference in your own words, then draft a one-page test strategy for a product.
- **Entry and exit criteria.** Write realistic ones for a sprint. Avoid vague statements like "all bugs fixed".
- **Estimation.** Estimate the testing effort for a feature with two methods, such as test-case counting and three-point estimation, and compare.
- **Metrics.** Choose four metrics (for example defect detection percentage, pass rate, escaped defects) and for each one explain how it could mislead.

### Final capstone (week 9)

Choose a feature from a public demo app, and deliver a complete mini testing cycle:

1. requirement review with findings
2. risk analysis
3. one-page test plan
4. designed test cases, with techniques named
5. execution with at least five well-written bug reports
6. a test summary report with metrics and your recommendation (release or not, and why)

Publish a sanitized version on GitHub and write a post about it. This is a strong portfolio piece, because it shows judgment and not just tool use.

----

---
For extra practice, ISTQB publishes free CTFL sample exams. Taking one at the end of Phase 1 and another after Phase 3 gives you an objective measure of progress, even if you never take the certification. Use the book *Conhecimento Básico em Testes de Software* as your reference throughout, and go to its test techniques chapters first.

This replaces the earlier schedule for as long as the program runs. If you want to keep the API automation project alive, reduce it to Saturday only, or to the mutation challenge above, which already uses code.
