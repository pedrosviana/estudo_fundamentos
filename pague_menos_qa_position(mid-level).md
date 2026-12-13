# Job posting (translated) and adapted roadmap

## Translation: QA Analyst (mid-level), Pague Menos

**Responsibilities and duties**

- Plan, design, execute and maintain test cases and test scripts (manual, automated, functional, exploratory, regression and integration), ensuring coverage of business requirements.
- Identify, log, document, prioritize and track defects, ensuring they are properly handled through to validation of the fix.
- Analyze requirements, acceptance criteria and functional specifications, helping to identify risks and inconsistencies early.
- Validate fixes and new features, ensuring the quality, stability and compliance of deliverables before release to production.
- Support the creation, maintenance and evolution of automated tests, following the standards and best practices defined by the area.
- Collaborate with cross-functional teams, taking part in agile ceremonies and contributing to solution definition with a focus on product quality.
- Write and keep up to date test documentation, execution evidence, metrics and quality records.
- Contribute to the continuous improvement of Quality Assurance processes, tools and practices, promoting greater efficiency and reliability in deliveries.
- Comply with and spread the Software Quality standards, methodologies and best practices established by the organization.
- Pursue continuous technical learning, keeping up with new technologies, tools and methodologies related to Software Quality.

**Requirements and qualifications**

- Completed degree in Computer Science, Software Engineering, Information Systems or related fields.
- Planning, design and execution of manual, automated, exploratory and regression tests.
- Analysis of requirements, business rules and acceptance criteria.
- Knowledge of test automation and maintenance of automated scripts.
- Basic SQL knowledge for data validation.
- Use of test and defect management tools, such as Azure DevOps.
- Knowledge of agile methodologies (Scrum and Kanban).
- Collaboration with cross-functional teams and technical communication of tests.

## What this posting tells you

Read the wording carefully, because it shows where the weight is:

- **Automation is "knowledge" and "support/maintenance"**, not "build frameworks from scratch". For a mid-level role, they want someone who can read, run, fix and extend automated tests. This is good news, because your API and database background fits it, and you don't need to become an automation architect first.
- **Test design, requirements analysis and defect handling are the core.** Most of the responsibilities are about analysis, coverage, risk and documentation. That's exactly what your fundamentals program trains.
- **Azure DevOps and Kanban are new items** compared with the plan we built, so they need to be added.
- **SQL is "basic, for data validation"**, which you already do, so it only needs sharpening.

## Requirements vs. your plan

| Requirement | Your likely position | What to do | Proof you can show |
|---|---|---|---|
| Manual, exploratory and regression testing | Strong experience | Fundamentals program, with exploratory charters and a regression suite design | Capstone test cases and a short post |
| Requirements, business rules, acceptance criteria | Probably intuitive, but not formalized | Static testing, decision tables, Given/When/Then, Three Amigos | Requirement review with findings |
| Defect management | Experienced | Defect lifecycle exercises, severity vs. priority | Well-written bug reports |
| Test automation and script maintenance | Partial gap | API automation first, then Playwright for a few flows; practice reading and fixing broken tests | GitHub project with CI |
| Basic SQL for validation | Have some | Joins, aggregations, comparing UI/API data against the database | A short write-up of validation queries |
| **Azure DevOps** | **Likely a gap** | Use Boards for work items and bugs, learn Test Plans concepts and Pipelines basics | Screenshots or a project in a free organization |
| **Scrum and Kanban** | Probably Scrum only | Learn both, including Kanban metrics (WIP limits, cycle time, lead time) | Ability to compare them in an interview |
| Cross-team collaboration and technical communication | Experience, but needs examples | Practice explaining tests, risks and bugs clearly, in writing and aloud | Interview stories using a clear structure |

The degree requirement is outside what studying can change. If you have it, fine. If not, apply anyway, because experience and a visible portfolio often weigh heavily, but expect that some filters will be strict.

## Adapted roadmap

The pace stays the same (30 minutes on weekdays, 90 on Saturday), and it keeps the structure of one main focus, one secondary and one glimpse per phase.

### Phase A: Fundamentals and test design (weeks 1 to 6)

- **Main:** the Fundamentals Mastery Program, Phases 1 and 2 (basics, equivalence partitioning, boundary values, decision tables, state transition, exploratory testing, test case writing).
- **Secondary: Azure DevOps Boards.** Create a free Azure DevOps organization. Log your practice bugs and test cases as work items there, instead of in a document, so the tool becomes natural.
- **Glimpse:** SQL refresher, one short session a week.

Check current licensing, because Boards, Repos and Pipelines have a free tier, but Test Plans may need a trial or paid license. If you can't access it, learn its concepts (test plans, suites, test cases, runs) from Microsoft's free documentation and keep the practice in Boards.

### Phase B: Agile, planning and SQL (weeks 7 to 9)

- **Main:** the fundamentals program, Phase 3 (Scrum, test planning, risk, metrics), with one change: add **Kanban** to week 7. Learn WIP limits, flow, cycle time and lead time, and write a comparison of how testing works in Scrum vs. Kanban.
- **Secondary: SQL for validation.** Practice joins, `GROUP BY`, `COUNT`, finding duplicates, orphan records and mismatches between two tables. Exercise: compare an API response with the data it should come from.
- **Glimpse:** read automated test code from a public repository and try to understand it.

### Phase C: Automation, Git and CI (weeks 10 to 17)

- **Main:** API automation with the project from the earlier plan (pytest and requests, or your chosen stack), then a few UI flows with Playwright. Include a practice in **maintenance**: deliberately break tests (change a selector, an endpoint, an expected value), then diagnose and fix them. The posting says "maintenance", so show you can do it.
- **Secondary:** Git workflow and a CI pipeline. Use GitHub Actions or Azure Pipelines, since the second one matches what the company uses.
- **Glimpse:** AI as a tool, for generating test ideas and reviewing your code, always checking the output.

### Phase D: Packaging and applying (start around week 9, intensify from week 17)

Don't wait to finish everything before applying. Once you've done Phases A and B, you already cover most of the posting, and you can apply while you work on automation.

- Rewrite your CV (in Portuguese for this posting) using the posting's own terms: exploratory, regression, acceptance criteria, Azure DevOps, Scrum, Kanban, SQL, automation.
- Update LinkedIn with a headline like "QA Analyst | Manual, API and database testing | Building automation skills".
- Prepare interview stories with this structure: situation, what you did, what happened, what you learned. Prepare at least one each about a serious bug, a requirement problem you caught early, and a disagreement with a developer.

## Domain practice: pharmacy and retail

Since you want this specific company, practice with the type of features a pharmacy retailer is likely to have, and treat these as examples, not as knowledge of their systems:

- **Decision tables:** discounts that depend on loyalty membership, health plan or partner, coupons and product category.
- **State transitions:** order lifecycle for online purchase and delivery or pickup (created, paid, separated, shipped, delivered, cancelled, returned).
- **Boundary values:** quantity limits, stock availability, minimum order values for free delivery.
- **Risk-based testing:** prescription-controlled products, payments and personal data (LGPD) deserve deeper testing than a promotional banner.
- **SQL validation:** stock counts, order totals against line items, price consistency.

Mentioning these in an interview shows you can think about the business, not only about tools.

## Tip before you apply

Check which automation tools and languages the team uses, either in the full job description or by asking the recruiter. If the stack is, for example, Playwright, Cypress, Selenium or Robot Framework, the Phase C choices should match it. The core skills transfer, but matching the stack makes your portfolio more relevant.
