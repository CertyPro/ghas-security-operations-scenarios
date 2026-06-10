# Incident 002 - Critical dependency vulnerability

**Feature:** Dependabot
**Difficulty:** Intermediate
**Time:** 30 to 45 minutes

## The situation

Overnight, a new advisory was published in the GitHub Advisory Database for a popular library. The next morning Dependabot raises alerts across several CertyPro repositories that depend on it. The loudest one is on `reporting-api`, an internal service that generates PDF reports for the finance team. The vulnerable library is used there to parse uploaded templates.

The advisory describes a **remote code execution** flaw rated **Critical (CVSS 9.8)**. The headline reads badly. Your job is to decide whether the headline matches your actual risk, and how fast to move.

## The alert(s) seen

```
Dependabot alert
Package:      example-template-parser (npm)
Severity:     Critical
CVSS:         9.8 (CVSS v3.1)
Advisory:     GHSA-xxxx-xxxx-xxxx (training placeholder)
Vulnerable:   >= 2.0.0, < 2.4.1
Patched:      2.4.1
Manifest:     package.json
Dependency:   Direct
State:        Open
```

Dependabot also tells you a patched version (`2.4.1`) exists and offers to open a pull request to bump it.

## Your task

1. **Triage.** A Critical CVSS score is not the same as a Critical priority for **your** service. Work through exploitability and reachability before you decide the timeline.
2. **Respond.** Work the dependency vulnerability playbook: confirm the version in use, check whether the vulnerable code path is reachable, plan and test the upgrade, and deploy. Decide whether to accept Dependabot's pull request as-is.
3. **Record.** Note the version moved from and to, the tests you ran, and the reasoning behind your priority.

Use `playbooks/dependency-vulnerability-response.md`, `triage/exploitability.md`, and `triage/reachability.md`.

## Consider

- [ ] Is the vulnerable function actually **called** by your code, or is it dead weight pulled in transitively? See `triage/reachability.md`.
- [ ] Can an attacker reach the vulnerable path with input they control? The flaw needs a malicious template; who can upload templates, and are they authenticated internal users only?
- [ ] Is there a public, weaponised exploit, or only a theoretical advisory? See `triage/exploitability.md`. (For this training repo, assume **no** public exploit exists yet.)
- [ ] The service handles finance data. How does `triage/business-criticality.md` change the answer compared with a throwaway internal tool?
- [ ] The patch is a **patch-level** bump (2.4.0 to 2.4.1). Is that likely to be low risk to apply, and how do you verify it does not break report generation?
- [ ] If you genuinely could not upgrade today, which Dependabot **dismissal reason** would be honest: **A fix has already been started**, **No bandwidth to fix this**, **Risk is tolerable to this project**, **This alert is inaccurate**, or **Vulnerable code is not actually used**? (In this incident you **can** upgrade, so you should fix, not dismiss.)
- [ ] Do other repos use the same library, and should you batch the fix across them?

## Deliverable

A completed incident response template plus a triage decision template. Your write-up should:

- Separate the **advisory severity** (Critical, 9.8) from the **priority you assigned** to `reporting-api`, and explain the gap or the agreement between them.
- Show your reachability finding: is `parse()` on the vulnerable code path actually invoked, and with attacker-influenced input?
- Record the exploitability check: no known public exploit, but trivial to weaponise once one appears, so do not wait.
- State the resolution: accept the Dependabot pull request to `2.4.1`, run the report-generation test suite, deploy. The alert then auto-closes when the fix lands - you should not dismiss it.
- If you chose to dismiss anywhere, name the exact reason and defend it.
