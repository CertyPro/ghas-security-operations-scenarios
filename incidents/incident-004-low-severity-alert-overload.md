# Incident 004 - Low-severity alert overload

**Feature:** Dependabot and Code Scanning
**Difficulty:** Intermediate
**Time:** 45 to 60 minutes

## The situation

A new team inherits an older CertyPro repository, `legacy-admin`. GHAS has been on for months but nobody triaged the output. The Security tab now shows **412 open alerts**: a wall of mostly **Low** and a few **Medium** Dependabot alerts, plus a scattering of **Note** and **Warning** code scanning findings. Morale is low and people are talking about turning the scanners off because "it is just noise".

Your job is not to fix all 412. It is to impose order so the queue becomes manageable and the genuinely dangerous items surface. This incident is about **prioritisation and noise reduction**, the everyday reality of security operations.

## The alert(s) seen

A representative slice of the queue:

```
Dependabot: 318 Low, 71 Medium, 0 High, 0 Critical
Code scanning: 18 Note, 5 Warning, 0 Error
Examples:
  - Low: ReDoS in a logging helper only used at build time (dev dependency)
  - Low: prototype pollution in a transitive package never called at runtime
  - Medium: open redirect in an auth callback that IS reachable from the internet
  - Note (CodeQL): "Unused variable" style hygiene finding
  - Warning (CodeQL): missing rate limiting on a public login route
```

## Your task

1. **Triage at scale.** You cannot read 412 alerts one by one with full care. Build a prioritisation pass: sort and group, find the few that are reachable and exploitable, and demote the many that are not.
2. **Respond.** Fix or schedule the genuinely risky items first. For the long tail of low-risk findings, decide honestly between fixing, scheduling, and dismissing with the correct reason.
3. **Record.** Capture your triage rules so the next person does not start from scratch.

Use every file in `triage/`, plus `playbooks/false-positive-review.md` and the relevant response playbooks.

## Consider

- [ ] Severity sorts the list; it does **not** set your priority. The **Medium** open redirect on an internet-facing auth route likely outranks **318 Lows**. See `triage/severity-vs-priority.md`.
- [ ] Which alerts are on code that actually **runs in production** versus dev-only or build-time tooling? Reachability is your strongest filter here. See `triage/reachability.md`.
- [ ] Which are **exploitable in your context** (reachable with attacker-controlled input) versus theoretical? See `triage/exploitability.md`.
- [ ] For Dependabot Lows on transitive packages that are never called, is **Vulnerable code is not actually used** an honest dismissal reason? When is **Risk is tolerable to this project** more honest?
- [ ] For the CodeQL "unused variable" hygiene Note, is that a security issue at all, or a candidate for **Won't fix** (or a different, non-security workflow)?
- [ ] Beware blanket dismissal. Dismissing everything to reach inbox zero is **not** triage. Each dismissal must carry an honest reason.
- [ ] What guard stops the queue refilling: scheduled Dependabot updates, grouped pull requests, push protection, required checks?

## Deliverable

A completed incident response template (treat the **whole queue** as the incident) plus a triage decision template for **at least three** representative alerts of different kinds. Your write-up should:

- Describe your scaling method: how you sorted, grouped, and filtered 412 alerts down to a short list that matters.
- Name the **top item** (the internet-facing open redirect) and justify it ranking above hundreds of Lows.
- Show at least one honest **fix**, one honest **schedule**, and one honest **dismissal** with the exact Dependabot or code scanning reason.
- Make clear that dismissals are justified per item, never a bulk "clear all".
- List the controls you put in place to keep the queue from rotting again.
