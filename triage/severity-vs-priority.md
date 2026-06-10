# Severity versus priority

The single most common triage mistake is treating the severity label on an alert as if it were your to-do order. It is not. **Severity describes the flaw. Priority describes what you should do about it, and when, in your context.**

## Severity

Severity is an intrinsic property of the vulnerability, assigned by someone who has never seen your system.

- For dependencies, GitHub shows **Low, Medium, High, Critical**, often backed by a **CVSS** score (0.0 to 10.0).
- For code scanning, CodeQL alerts carry a severity such as **Note, Warning, Error**, and a security severity (low, medium, high, critical).
- For secrets, there is no CVSS, but a verified **Active** secret is inherently serious.

Severity answers: "How bad is this kind of flaw in the abstract?" It does **not** know whether the flawed code runs, whether an attacker can reach it, or how valuable the asset behind it is.

## Priority

Priority is **your** decision. It combines severity with three context factors, each of which has its own explainer:

- **Exploitability** - can it actually be attacked in your setup? See `exploitability.md`.
- **Reachability** - does the vulnerable code even run, and with attacker-influenced input? See `reachability.md`.
- **Business criticality** - what is the value of the asset at risk? See `business-criticality.md`.

A rough way to hold it in your head:

```
priority  =  severity  x  exploitability  x  reachability  x  business value
```

This is not a formula to compute; it is a reminder that a high number in one column can be cancelled by a near-zero in another.

## How this changes the response

| Situation                                                              | Severity | Priority | Why                                                            |
| --------------------------------------------------------------------- | -------- | -------- | ------------------------------------------------------------- |
| Critical RCE in a dependency that is never called at runtime           | Critical | Lower    | Not reachable, so not exploitable in your context             |
| Medium open redirect on an internet-facing login route                | Medium   | Higher   | Reachable, attacker-controlled input, exposed to the world    |
| Low ReDoS in a build-only dev tool                                     | Low      | Lowest   | Not in production, no attacker path                           |
| High SQL injection on a live endpoint                                  | High     | Highest  | Reachable, exploitable, real data behind it                  |
| Active secret on a public repo                                         | n/a      | Highest  | Live credential, world-readable, assume already compromised   |

Notice that a **Medium can outrank hundreds of Criticals** once you weigh reachability and exposure. That is the lesson of incident 004.

## Practical rules

- Sort by severity to get a first view, then **re-rank by priority** before you touch anything.
- Never let a scary CVSS number stampede you into firefighting something that cannot be reached.
- Never let a Low label lull you into ignoring something that is reachable and internet-facing.
- A verified **Active** secret jumps the queue regardless of any other factor.

## Where it shows up in the incidents

- Incident 002: a Critical (9.8) advisory whose priority you must judge by reachability and exploitability.
- Incident 004: a queue where a single Medium outranks hundreds of Lows.
- Incidents 001 and 005: Active secrets that go straight to the top.
