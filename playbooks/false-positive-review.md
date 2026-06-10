# Playbook - False positive review

**Use for:** any alert you suspect is not a genuine risk, across secret scanning, Dependabot, and code scanning. Heavily used in incident 004.

A false positive review is a discipline, not a shortcut. The aim is to dismiss alerts that are genuinely not risks **with evidence and the correct reason**, while never using "false positive" as a lazy way to empty the queue. A wrongly dismissed alert is a vulnerability you have chosen to hide from yourself.

## The principle

```
A dismissal is a documented security decision.
It must carry an honest reason and the evidence behind it.
Bulk-clearing the queue is the opposite of triage.
```

## Step 1 - Understand what the tool actually claimed

- **Code scanning (CodeQL):** the claim is a **data-flow path** from an untrusted source to a dangerous sink. To call it false, you must show the path is broken (real sanitisation) or the source is not attacker-controlled.
- **Dependabot:** the claim is that a vulnerable version of a package is present. To call it inaccurate, you must show the version or applicability is wrong. To call it not-used, you must show the vulnerable code is never reached.
- **Secret scanning:** the claim is that a string matches a secret pattern. To call it false, you must show it is not a real or usable credential.

## Step 2 - Investigate before you judge

- Reproduce or trace the issue. Do not dismiss on a hunch.
- For code scanning, follow each step of the path. Is there genuine validation, or just code that *looks* like validation?
- For dependencies, check the call graph and whether the package is runtime or dev-only. See `triage/reachability.md`.
- For secrets, check whether the value is live (`Active`), a placeholder, or a test fixture.

## Step 3 - Choose the correct outcome and reason

Most "I think this is a false positive" alerts fall into one of these honest outcomes:

| You found                                          | Correct action                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------------- |
| Not a real vulnerability (path broken / not a secret) | Dismiss. Code scanning: **False positive**. Secret: **False positive**. |
| Real flaw but only in test code                    | Code scanning: **Used in tests**. Secret: **Used in tests**.              |
| Real, but vulnerable code never runs               | Dependabot: **Vulnerable code is not actually used**.                     |
| Real, low value, deliberately accepted             | Dependabot: **Risk is tolerable to this project**. Code scanning: **Won't fix**. |
| Real and reachable                                 | **Not a false positive.** Fix it. Do not dismiss.                        |

## Step 4 - Record your reasoning

Every dismissal should leave a trail:

- the reason chosen,
- a one-line justification (what you checked and why it is safe),
- ideally a comment on the alert so the next person sees the working.

The standard to aim for: an auditor reading only your dismissal reason and comment should be able to agree without re-investigating.

## Step 5 - Watch for these traps

- **"Internal only" is not a false positive.** Insiders can be hostile or compromised; access changes. (Incident 003.)
- **"No exploit exists yet" is not a false positive.** It is a statement about today. Usually it means fix-on-a-timeline, not dismiss. (See `triage/exploitability.md`.)
- **A secret in history that is now removed is not a false positive.** It was real; the correct closure is **Revoked** after you kill the credential. (See `playbooks/secret-leak-response.md`.)
- **Bulk dismissal to reach inbox zero** is the cardinal sin. Each alert earns its own decision.

## Where it shows up in the incidents

- Incident 004: separating genuine non-risks from the must-fix items across a 412-alert queue.
- Incident 003: rejecting a tempting but wrong false-positive argument for a real injection.
