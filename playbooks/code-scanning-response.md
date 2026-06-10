# Playbook - Code scanning response

**Use for:** incident 003, the code scanning items in incident 004, and any CodeQL or third-party code scanning alert.

Code scanning finds flaws in **your own code**. The work is to confirm whether the finding is real, fix it properly when it is, and dismiss it honestly when it is not.

## Order of operations

```
1. Read the alert + data-flow path   ->   2. Confirm true / false positive   ->   3. Fix at the root   ->   4. Re-scan to verify   ->   5. Close (auto) or dismiss with reason
```

## Step 1 - Read the alert and its data-flow path

1. Open the alert. Note the **rule**, **severity**, **file**, and **line**.
2. For CodeQL, follow the **data-flow path**: the **source** (where untrusted input enters), the **sink** (the dangerous operation), and every step between. This is the evidence.
3. Note whether the alert is on a pull request (catch it before merge) or on an existing branch.

## Step 2 - Confirm true positive or false positive

1. Walk the path yourself. Ask: **can untrusted input really reach the sink with no effective sanitisation in between?**
   - If yes - it is a **true positive**. Proceed to fix.
   - If the path is broken by genuine validation or the source is not actually attacker-controlled - it may be a **false positive**.
2. Resist weak excuses. "Internal staff only" (incident 003) does **not** make an injection a false positive: insiders can be malicious or compromised, and authorisation changes.
3. Reproduce or reason through the flaw so your conclusion is defensible.

## Step 3 - Fix at the root

Fix the class of flaw, not just the symptom:

- **SQL injection** - use **parameterised queries / prepared statements** so user input can never alter query structure. Do not hand-roll escaping.
- **Command injection** - avoid shelling out with user input; use safe APIs and strict allow-lists.
- **Cross-site scripting** - contextual output encoding; do not build HTML by string concatenation from untrusted input.
- **Path traversal** - canonicalise and validate paths against an allow-listed base directory.

The test of a good fix: it **removes the data-flow path** CodeQL drew, rather than papering over one route to the sink.

## Step 4 - Re-scan to verify

1. Push the fix. CodeQL **re-runs** on the new commit.
2. Confirm the alert **closes automatically** because the source-to-sink path no longer exists.
3. If it is still open, your fix did not break the path - look again.

## Step 5 - Close or dismiss

1. A genuinely fixed alert **auto-closes**; you do not manually dismiss it.
2. **Dismiss** only when you are deliberately **not** fixing, and pick the honest reason (table below).
3. For confirmed, fixable, live flaws (incident 003), **none** of the dismissal reasons applies - you fix.

## Dismissal reason reference (code scanning)

| Reason            | Use when                                                                       |
| ----------------- | ------------------------------------------------------------------------------ |
| **False positive**| You confirmed it is not a real vulnerability (the path is genuinely broken).    |
| **Won't fix**     | Real, but you are accepting the risk and not fixing. Justify and record it.     |
| **Used in tests** | The flagged code lives only in test code and is not a production risk.          |

## Prevent recurrence

- Make code scanning a **required check** on protected branches so an unresolved high-severity alert cannot merge.
- Catch findings on the **pull request** (as in incident 003) rather than after merge.
- Feed recurring true positives back into developer training.
