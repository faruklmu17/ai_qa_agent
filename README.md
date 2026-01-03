# AI Acceptance-to-Playwright (V0)

> AI-assisted generation of Playwright tests from acceptance criteria — with QA in the loop.

---

## What is this?

This project provides a **GitHub Action** that reads acceptance tests written in plain text (in a PR or file), generates **reviewable Playwright tests** using the real DOM, runs them in CI, and publishes the results.

The AI **suggests** tests — it does **not** auto-commit or auto-merge. Humans stay in control.

---

## Why this exists

Teams often write acceptance criteria but struggle to:

* turn them into automated tests quickly
* keep tests in sync with PR changes
* get fast feedback without digging through CI logs

This tool helps bridge that gap by converting acceptance criteria into executable Playwright tests **at PR time**.

---

## Key Principles (V0)

* ✅ Runs entirely in GitHub Actions
* ✅ Uses Playwright to inspect the real DOM
* ✅ Generates tests as artifacts / PR comments (not committed)
* ✅ Enforces stable selector rules
* ✅ QA reviews before anything ships

---

## How it works (V0)

1. Developer opens or updates a PR
2. Acceptance tests are read from:

   * PR description (recommended), or
   * `acceptance/*.md`
3. GitHub Action:

   * launches the app
   * captures DOM + accessibility snapshot
   * generates Playwright tests
4. Tests run in CI
5. Results and generated tests are uploaded as artifacts

---

## Acceptance Test Format

Simple, structured plain text works best.

Example:

```
GIVEN I am on the signup page
WHEN I enter a valid email
AND I click the Sign Up button
THEN I see a success message
```

---

## Selector Rules (Important)

To keep tests stable, the generator follows these rules:

* Prefer `getByRole`
* Prefer `getByLabel`
* Prefer `getByTestId`
* ❌ No XPath
* ❌ No complex CSS selectors
* ❌ No hard-coded waits

If a step cannot be mapped safely, it is skipped with a warning.

---

## What V0 does NOT do

* ❌ No auto-commits
* ❌ No auto-merging
* ❌ No guessing selectors
* ❌ No replacing QA judgment
* ❌ No cross-repo history (yet)

---

## Outputs

Each run produces:

* Generated Playwright test files
* Playwright JSON / HTML reports
* A summary of:

  * covered steps
  * skipped steps
  * assumptions made

---

## Installation (V0 – example)

```yaml
name: AI Acceptance Tests

on:
  pull_request:

jobs:
  ai-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: your-org/ai-acceptance-to-playwright@v0
        with:
          openai_api_key: ${{ secrets.OPENAI_API_KEY }}
```

*(Exact inputs may change during V0 development.)*

---

## Who this is for

* Playwright teams
* QA engineers
* CI-driven workflows
* Teams that want faster test coverage without sacrificing quality

---

## Roadmap (High Level)

* Label-based auto-commit (opt-in)
* DOM diff awareness
* Test stability tracking
* Browser extension integration
* MCP-based DOM tooling

---

## Disclaimer

This is an **AI-assisted tool**, not a replacement for QA or test design.
Generated tests must be reviewed before being merged.

---

