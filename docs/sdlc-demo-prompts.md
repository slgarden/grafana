# Grafana SDLC Demo — Cursor Prompts

Small feature: improve public dashboard share settings summary copy in `SettingsSummary.tsx`.

---

## 1. Plan

> We're demoing the SDLC on this Grafana repo. Propose a small frontend-only change to the public dashboard share settings summary in `public/app/features/dashboard/components/ShareModal/SharePublicDashboard/ConfigPublicDashboard/SettingsSummary.tsx`. Write a brief spec with problem, goal, acceptance criteria, and which files to touch. No backend or API changes.

---

## 2. Design

> Based on the plan, outline the design for clearer summary labels (time range, time picker, annotations). Keep existing props and i18n patterns; list exact copy changes and whether we need a new test file or can extend `SharePublicDashboard.test.tsx`.

---

## 3. Write

> Implement the design: update `SettingsSummary.tsx` with friendlier copy using `t()` / `Trans`, and add or extend unit tests in the SharePublicDashboard test folder. Match surrounding Grafana patterns; don't change unrelated code.

---

## 4. Review

> Run Cursor Bugbot on the uncommitted changes. Focus on regressions, missing tests, accessibility, i18n usage, and whether the public dashboard settings summary still preserves existing behavior. Summarize findings and suggest fixes.

---

## 5. Test

> Run the targeted Jest tests for SharePublicDashboard / SettingsSummary (`yarn jest --no-watch` on the relevant files). Report pass/fail; if anything fails, fix and re-run. Optionally note manual check: Share → Public dashboard tab in a running Grafana instance.

---

## 6. Deploy

> Prepare this change for merge: summarize the diff for a PR (title, 2–3 bullet summary, test plan). Do not push without approval. Describe what CI would run on the PR and what "done" means for this demo (reviewed PR, green checks).
