# Capstone: Build a Real-Time QA Agent in n8n

## 1. Format

| Item | Detail |
| --- | --- |
| Total time | 3 hours |
| Team size | 4-5 students |
| Build time | 2 hr 30 min |
| Demo time | Last 30 min (about 5-6 min per team) |
| Tools | n8n, any LLM of your choice (OpenAI, Claude, Gemini, Groq, Ollama), n8n Data Tables |
| Jira | Optional. If Jira is not working, use a Data Table as the fallback |

## 2. Rules

1. Pick ONE of the 4 options below.
2. Do not copy the instructor's workflows. Each option has a twist, so adapt the pattern.
3. Use the sample input provided (or your own, if you prefer).
4. Every workflow must have:
   - A trigger (Form, Manual or Webhook)
   - At least one LLM step with a good prompt (use the prompt framework from Day 2)
   - Structured JSON output (Structured Output Parser)
   - Results stored in a Data Table
5. Finish the "Must-Have" tier first. Only then try "Stretch Goals".
6. Assign roles in your team so everyone contributes:
   - Workflow builder
   - Prompt engineer
   - Data Table and sample data owner
   - Tester (tries good and bad inputs)
   - Demo presenter

## 3. Suggested Timeline

| Time | Activity |
| --- | --- |
| 0:00-0:15 | Pick an option, read it fully, assign roles, create the Data Tables |
| 0:15-0:45 | Build the trigger and first LLM step, and test it with the sample input |
| 0:45-1:45 | Build the remaining flow (loop, routing, approval, storage) |
| 1:45-2:30 | Test with bad inputs, fix errors, try stretch goals, prepare the demo |
| 2:30-3:00 | Team demos |

## 4. Common Setup (do this first, about 10 min)

- [ ] n8n is running at `localhost:5678`
- [ ] LLM credential added and tested with a simple Manual Trigger → LLM node
- [ ] Data Tables created (see your option)
- [ ] Sample input saved in a place you can paste from
- [ ] (Optional) Jira credential working. If not, skip it and use a Data Table

Public demo apps you can reference for context in prompts:
- SauceDemo: https://www.saucedemo.com (e-commerce UI: login, inventory, cart, checkout)
- Petstore API: https://petstore.swagger.io (REST API)

## 5. Demo Checklist (each team, 5-6 min)

1. Say the problem in one sentence (30 sec).
2. Show the workflow canvas (1 min).
3. Run it LIVE with the sample input (2 min).
4. Show the Data Table output (1 min).
5. Say what you would add next (30 sec).

---

# OPTION 1: Release Notes to Regression Checklist Agent

## Real-world problem
Before every release, QA gets a list of "what's shipping" and has to decide what to regression test. Doing this manually takes an hour and items get missed.

## Goal
Paste release notes. The agent splits them into items, tags each item, rates its risk, and produces a regression checklist grouped by area.

## Base you already learned
Forms, Loop, Structured Output Parser, Switch, Data Tables, Human-in-the-Loop.

## Your twist
The input is a whole release note (many items), not a single story. The output is a checklist grouped by area, not detailed test cases.

## Expected flow

```
Form (release notes text, release version)
  → LLM #1: split the text into a list of items (JSON array)
  → Loop over each item
      → LLM #2: classify item
          { area: UI|API|DB|Config, risk: High|Medium|Low, reason }
      → Data Table: ReleaseItems (insert row)
  → Switch on risk
      → High   → LLM #3: write 5 regression checks (thorough)
      → Medium → LLM #3: write 3 regression checks
      → Low    → LLM #3: write 1 smoke check
  → Data Table: RegressionChecklist (insert rows)
  → (Optional) Jira comment or Data Table "JiraFallback"
```

## Data Tables to create

**ReleaseItems**
| Column | Type |
| --- | --- |
| release_version | string |
| item_text | string |
| area | string |
| risk | string |
| reason | string |

**RegressionChecklist**
| Column | Type |
| --- | --- |
| release_version | string |
| item_text | string |
| area | string |
| risk | string |
| check_description | string |
| priority | string |

## Must-Have
- [ ] Form takes release notes and a version
- [ ] LLM splits the notes into items
- [ ] Loop classifies each item with area and risk (structured JSON)
- [ ] Results stored in `ReleaseItems`
- [ ] Switch routes by risk and generates checks
- [ ] Checks stored in `RegressionChecklist`

## Stretch Goals
- [ ] Human approval (Wait node) before the checklist is saved
- [ ] Add a "Final Summary" LLM step: total items, number of High risk, recommended regression time
- [ ] Error handling: if the LLM fails on one item, continue with the others
- [ ] Post the summary to a Jira comment

## Prompt hints
- Give the LLM a fixed list of allowed values: `area` must be one of `UI, API, DB, Config`.
- Add a rule: "Do not invent items that are not in the release notes."
- Ask for JSON only.
- Add 1-2 few-shot examples of a classified item.

## Sample input

Release version: `v2.4.0`

```
Release Notes - SauceDemo Store v2.4.0

1. Checkout now supports guest checkout without login.
2. Added a new discount code field on the cart page (supports percentage and flat discounts).
3. Product sorting API now supports sort by rating (GET /api/products?sort=rating).
4. Fixed a bug where the cart badge count did not update after removing an item.
5. Database migration: added the column "loyalty_points" to the users table.
6. Updated the payment gateway SDK to the latest version.
7. Changed the session timeout from 30 minutes to 15 minutes (config change).
8. Footer links updated to the new company domain.
```

## Sample expected output (for reference only, yours may differ)

| Item | Area | Risk |
| --- | --- | --- |
| Guest checkout | UI | High |
| Discount code field | UI | High |
| Sort by rating API | API | Medium |
| Cart badge fix | UI | Low |
| loyalty_points migration | DB | High |
| Payment SDK update | API | High |
| Session timeout change | Config | Medium |
| Footer links | UI | Low |

---

# OPTION 2: Bug Report Quality Gate and Auto-Fixer

## Real-world problem
Poorly written bugs waste developer time ("login not working" with no steps). QA leads want a quality check before bugs reach developers.

## Goal
Take existing bugs from a Data Table. The agent scores each bug's quality. Good bugs pass. Weak bugs are rewritten by the agent and reviewed by a human.

## Base you already learned
Data Tables, Loop, Structured Output Parser, IF routing, the Smart Bug Report prompt, Human-in-the-Loop, Test Case Review scoring.

## Your twist
You start from existing bugs and score them. You do not generate a new bug from a rough note. The routing depends on the score.

## Expected flow

```
Manual Trigger
  → Data Table: Get rows from RawBugs
  → Loop over each bug
      → LLM #1: score the bug
          { steps_score, expected_actual_score, environment_score,
            evidence_score, total_score (0-100), missing_items[] }
      → IF total_score >= 70
          TRUE  → Data Table: BugQualityResults (status = "Pass")
          FALSE → LLM #2: rewrite the bug, and list assumptions
                → Wait node: human approval
                → Data Table: BugQualityResults (status = "Fixed" or "Rejected")
  → Final summary: counts of Pass / Fixed / Rejected
```

## Data Tables to create

**RawBugs** (paste the sample data below)
| Column | Type |
| --- | --- |
| bug_id | string |
| title | string |
| description | string |

**BugQualityResults**
| Column | Type |
| --- | --- |
| bug_id | string |
| original_title | string |
| score | number |
| status | string |
| missing_items | string |
| rewritten_title | string |
| rewritten_description | string |
| assumptions | string |

## Must-Have
- [ ] Read bugs from the `RawBugs` Data Table
- [ ] Loop and score each bug with structured JSON
- [ ] IF routes by score (threshold 70)
- [ ] LLM rewrites weak bugs
- [ ] All results stored in `BugQualityResults`

## Stretch Goals
- [ ] Wait node approval before saving a rewritten bug
- [ ] The rewrite must list assumptions and must NOT invent facts (use the "assumption reporting" technique)
- [ ] Create a real Jira bug for approved fixed bugs (or a Data Table fallback)
- [ ] Final summary: average quality score of the backlog and the top 3 most common missing items

## Prompt hints
- Define the scoring rubric inside the prompt (for example steps = 25 points, expected vs actual = 25, and so on).
- For the rewrite prompt, add: "If information is missing, write `NEEDS INFO: <what>`. Do not make it up."
- Output JSON only.

## Sample input: `RawBugs` (8 rows)

| bug_id | title | description |
| --- | --- | --- |
| B-101 | Login not working | Cannot login. Please fix. |
| B-102 | Locked out user shows wrong message | Steps: 1) Open saucedemo.com 2) Enter username locked_out_user and password secret_sauce 3) Click Login. Expected: message "Sorry, this user has been locked out." Actual: the same message appears but with no red error icon. Browser: Chrome 126, macOS. Screenshot attached. |
| B-103 | Cart is broken | Items disappear sometimes. |
| B-104 | Cart badge count wrong after removing item | Steps: 1) Login as standard_user 2) Add 3 items 3) Remove 1 item from the cart page. Expected: badge shows 2. Actual: badge still shows 3 until the page is refreshed. Env: Chrome, Windows 11. |
| B-105 | Checkout crash | App crashed on checkout. Happened twice. |
| B-106 | Price shows wrong on product page | Steps: Open any product. Price is different from the inventory page. Not sure which product. |
| B-107 | Sort by price low to high is not sorted correctly | Steps: 1) Login as problem_user 2) Select "Price (low to high)" on the inventory page. Expected: prices ascending. Actual: order is random. Browser: Firefox 127. |
| B-108 | Slow | The app is slow today. |

---

# OPTION 3: Test Failure Log to Plain-English Triage Digest

## Real-world problem
After a CI run fails, QA gets a wall of log text. Developers, managers and the team chat each need a different kind of message, and writing all three takes time.

## Goal
Paste a raw failure log. The agent extracts the error and the likely cause, and writes three audience-specific summaries.

## Base you already learned
Forms, LLM prompt framework, Structured Output Parser, Data Tables, failure classification.

## Your twist
The input is a raw pasted log (CI console, API error or stack trace), not a Playwright report. The output is three versions of the message for three audiences. No Jira is needed.

## Expected flow

```
Form (log text, source: CI | API | App, build_id)
  → LLM #1: analyse log (structured JSON)
      { error_type, failing_component, likely_cause,
        category: App Defect|Automation Defect|Data|Environment|Flaky,
        confidence: High|Medium|Low, evidence[] }
  → IF confidence = Low
        → add "needs human review" flag
  → LLM #2: write 3 summaries
      { team_update (1 line, chat style),
        developer_summary (technical, with evidence),
        manager_summary (plain English, impact and next step) }
  → Data Table: FailureDigest (insert)
```

## Data Table to create

**FailureDigest**
| Column | Type |
| --- | --- |
| build_id | string |
| source | string |
| error_type | string |
| failing_component | string |
| category | string |
| confidence | string |
| likely_cause | string |
| team_update | string |
| developer_summary | string |
| manager_summary | string |
| needs_review | boolean |

## Must-Have
- [ ] Form accepts a log, a source and a build id
- [ ] LLM extracts structured analysis (JSON)
- [ ] LLM writes the 3 summaries
- [ ] Everything stored in `FailureDigest`

## Stretch Goals
- [ ] IF routing on confidence, with a "needs review" flag
- [ ] Wait node: a human can edit the category before saving
- [ ] Add a Webhook trigger so a CI tool could post the log (test it with curl or Postman)
- [ ] Add a "next action" field: Retry / Raise Bug / Fix Test / Check Env
- [ ] Loop over multiple logs submitted together

## Prompt hints
- Tell the LLM: "Quote the exact log line as evidence. If no evidence exists, say so. Do not guess."
- Give each audience a clear style rule (manager: no jargon, under 40 words).
- Define the allowed values for `category`.

## Sample inputs (3 logs, so you can test the different categories)

### Log A (source: CI, build_id: BLD-5501)

```
Running 12 tests using 3 workers
  ✓ login.spec.ts:5 valid login (1.2s)
  ✘ checkout.spec.ts:18 complete purchase (30.1s)

  Error: expect(locator).toHaveText(expected)
  Locator: [data-test="complete-header"]
  Expected string: "Thank you for your order!"
  Received string: "Error: Payment service unavailable"
  Call log:
    - waiting for locator('[data-test="complete-header"]')
    - locator resolved to <h2 class="complete-header">Error: Payment service unavailable</h2>

  at checkout.spec.ts:24:48

  1 failed
  11 passed (45s)
```

### Log B (source: CI, build_id: BLD-5502)

```
  ✘ cart.spec.ts:9 remove item from cart (30.0s)

  TimeoutError: locator.click: Timeout 30000ms exceeded.
  Call log:
    - waiting for locator('#remove-sauce-labs-backpack-old')
    - locator did not resolve to any element

  at CartPage.removeItem (pages/CartPage.ts:22:30)
  at cart.spec.ts:12:5

  Note: the same test passed on the previous 4 builds.
  The app page was loaded successfully (HTTP 200).
```

### Log C (source: API, build_id: BLD-5503)

```
2026-10-17 10:42:11 INFO  POST /api/orders - request received
2026-10-17 10:42:11 INFO  Validating payload
2026-10-17 10:42:12 ERROR DB connection pool exhausted: timeout after 5000ms
2026-10-17 10:42:12 ERROR java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 5000ms
2026-10-17 10:42:12 WARN  Returning HTTP 503 to client
2026-10-17 10:42:14 ERROR DB connection pool exhausted: timeout after 5000ms
2026-10-17 10:42:15 WARN  Returning HTTP 503 to client
```

## Expected categories (for reference)
- Log A: Environment (payment service down), or App Defect (confidence Medium)
- Log B: Flaky or Automation Defect (locator name looks outdated and the test passed 4 times before)
- Log C: Environment or App Defect (DB pool exhausted)

---

# OPTION 4: Acceptance Criteria to Gherkin and Test Data Pack

## Real-world problem
BDD teams need `.feature` files in Given/When/Then format with example data tables. Writing these by hand is slow and the style varies from person to person.

## Goal
Take acceptance criteria and a small conventions document. The agent produces a Gherkin feature file with a Scenario Outline and an Examples data table, then validates the format.

## Base you already learned
Test Case Generator, Test Data Generator, Grounded generation (using context), Structured Output, validation stage, Data Tables.

## Your twist
The output is Gherkin (not a test-case table). Test data goes into an `Examples` table. A short conventions document grounds the output (tag rules and naming). A validation step checks the format.

## Expected flow

```
Form (feature name, acceptance criteria)
  → Set node: conventions text (paste the team conventions below)
  → LLM #1: generate Gherkin
      (uses the conventions as context; outputs JSON { feature_name, gherkin_text })
  → LLM #2 or Code/IF node: validate
      Checks: has Feature, has Scenario/Scenario Outline,
              every scenario has Given + When + Then,
              Examples table exists, tags follow the conventions
  → IF validation = Pass
        → Data Table: FeatureFiles (status = Valid)
     ELSE
        → LLM #3: fix the Gherkin using the validation errors
        → Data Table: FeatureFiles (status = Fixed)
```

## Data Table to create

**FeatureFiles**
| Column | Type |
| --- | --- |
| feature_name | string |
| gherkin_text | string |
| scenario_count | number |
| validation_status | string |
| validation_notes | string |

## Must-Have
- [ ] Form accepts a feature name and acceptance criteria
- [ ] The conventions document is passed to the LLM as context
- [ ] LLM generates Gherkin with at least one Scenario Outline plus an Examples table
- [ ] A validation step checks the Given/When/Then structure
- [ ] Results stored in `FeatureFiles`

## Stretch Goals
- [ ] If validation fails, the LLM auto-fixes it and re-validates
- [ ] Convert the Gherkin text into a downloadable `.feature` file (Convert to File node)
- [ ] Add a human approval (Wait node) before storing
- [ ] Generate a separate test data table with valid, invalid and boundary values
- [ ] Add a coverage check: each acceptance criterion maps to at least one scenario

## Prompt hints
- Paste the conventions into the prompt under a heading like "AUTHORITATIVE CONVENTIONS: follow these exactly".
- Add one short example of correct Gherkin as a one-shot example.
- Add a rule: "Use only the acceptance criteria given. If something is unclear, add a `# ASSUMPTION:` comment line."
- Ask for JSON where `gherkin_text` holds the feature file content.

## Team conventions (paste into the workflow as context)

```
GHERKIN CONVENTIONS
1. One Feature per file. The Feature title is in Title Case.
2. Every Scenario or Scenario Outline starts with a tag:
   @smoke      = core happy path (max 2 per feature)
   @regression = everything else
   @negative   = invalid input or error cases
3. Scenario names start with a verb, e.g. "Login with valid credentials".
4. Use "Scenario Outline" with an Examples table whenever the same flow is tested with different data.
5. Steps must be written from the user's point of view. Do not mention CSS selectors, IDs or URLs.
6. Maximum 6 steps per scenario.
7. Do not use "And" more than twice in a row.
8. Examples tables must include at least one valid row, one invalid row and one boundary row.
```

## Sample inputs

### Feature 1: Login

```
Feature name: User Login

Acceptance Criteria:
AC1: A user with a valid username and password can log in and is taken to the products page.
AC2: A user with a wrong password sees the error "Username and password do not match any user in this service".
AC3: A locked-out user sees the error "Sorry, this user has been locked out."
AC4: Username and password fields are both mandatory. Empty fields show "Username is required" or "Password is required".
```

### Feature 2: Checkout (use this one if Feature 1 is done early)

```
Feature name: Checkout Customer Information

Acceptance Criteria:
AC1: First name, last name and postal code are mandatory on the checkout information page.
AC2: Missing first name shows "Error: First Name is required".
AC3: Missing last name shows "Error: Last Name is required".
AC4: Missing postal code shows "Error: Postal Code is required".
AC5: With all fields valid, clicking Continue takes the user to the order overview page.
```

---

# Final Tips for All Teams

- Test with the sample input first, then try your own bad input (empty, very long, nonsense) and see what happens.
- If the LLM returns text instead of JSON, tighten the prompt ("Return ONLY valid JSON, no explanation").
- Use Execution History to debug a node that failed.
- Keep your workflow simple and working. A small flow that runs live beats a big flow that crashes.
- Rename your nodes to meaningful names so the audience can follow the canvas during the demo.
