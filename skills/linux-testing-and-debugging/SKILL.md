---
name: linux-testing-and-debugging
description: "Create and run test plans for any Linux build, desktop, app, update, install or recovery: VM and browser checks, evidence capture, regression and release qualification debugging."
---

# Linux Testing and Debugging

## Purpose
Prove that software works, find why it fails, and keep evidence. This skill covers test plans, VM and browser runs, logs, and regression debugging for any project. It merges Anthropic's webapp-testing approach for browser checks.

## When to use
- Writing or running a test plan for a release, feature, or fix.
- Testing an app or web page in a browser with Playwright.
- Debugging a failure found in a test run.

## Test plan rules
- List each check as one line with a pass condition and how to see it (screen, log line, command output).
- Give every check a status: PASS, FAIL, BLOCKED, or N/A, with the reason. BLOCKED means the environment cannot show it (for example a virtual GPU). Never mark a blocked check as passed.
- Capture evidence: screenshots, logs, file hashes. Name files with a step number and a clear label.
- Keep a clean environment per run: fresh VM snapshot or clean install so leftovers do not hide bugs.
- Re-run changed areas. A fix with no re-test is not done.

## VM testing
- Take a snapshot before the run so you can reset.
- Boot the real media, install, first boot, sign in, open the key apps.
- Read the journal (`journalctl -b -p err`, `systemctl --failed`). Separate your errors from the hypervisor's noise (virtual GPU drivers often warn; note that and move on).
- Record the ISO or build hash you tested.

## Browser testing (Playwright)
- Use native Playwright scripts. For a local server, start it, wait for `networkidle`, then inspect.
- Recon first: screenshot and read the DOM, find selectors from the rendered state, then act.
- Always close the browser. Use descriptive selectors (role, text, label) over fragile CSS paths.
- Read console errors and failed network requests as part of every run.
- Test keyboard only, focus order, narrow and wide viewports, and reduced motion where relevant.

## Debugging method
1. Reproduce. Write down the exact steps and the observed vs expected result.
2. Narrow. Isolate the layer: config, service, app, driver, or user setup.
3. Read the logs first; guess last. Look at the last error before the failure.
4. Form one hypothesis, test it with one change.
5. Fix the cause, add a regression check, and re-run the full affected plan.
6. Stop after two failed attempts on the same fault and report what is known.

## Evidence and reports
- Evidence folder per run with a notes file.
- Report: what was tested, results table, failures with log excerpts, and what was not tested.
- Never write a test result you did not run.

## Deliverables
Test plan, scripts, evidence folder, results table, and a clear list of remaining issues and untested items.
