# Triage decision - <alert reference>

> One per alert you are prioritising. In incident 004 you will fill in several. British English, no em dashes.

## The alert

- **Reference:** <alert type and id>
- **Repository / location:** <repo, file/package, line/version>
- **Tool:** <secret scanning / Dependabot / CodeQL>
- **Reported severity / validity:** <Critical / High / Medium / Low / Active>

## Step 1 - Severity (intrinsic)

What the label says about the flaw in the abstract, ignoring your context.

- **Severity / CVSS:** <value>
- **Note:** this is the starting point, not the answer. See `triage/severity-vs-priority.md`.

## Step 2 - Exploitability

See `triage/exploitability.md`.

- **Public exploit available?** <yes / no / unknown>
- **Known exploited in the wild?** <yes / no>
- **Preconditions to attack:** <none / authenticated / admin / local / rare config>
- **Attacker-controlled input reaches the flaw?** <yes / no>
- **Exploitability verdict:** <high / medium / low>

## Step 3 - Reachability

See `triage/reachability.md`.

- **Does the vulnerable code run?** <yes / no / dev-or-build-only>
- **Direct or transitive dependency?** <n/a for code scanning>
- **For CodeQL: is the source-to-sink path unbroken?** <yes / no / n/a>
- **Reachability verdict:** <reachable / not reachable>

## Step 4 - Business criticality

See `triage/business-criticality.md`.

- **Asset behind the alert:** <what it protects or does>
- **Data sensitivity / money / identity / availability:** <describe>
- **Blast radius:** <isolated / shared / cascading>
- **Business value verdict:** <high / medium / low>

## Step 5 - Priority decision

- **Priority assigned:** <Immediate / High / Medium / Low>
- **Reasoning (one paragraph):** how severity, exploitability, reachability, and business value combined to produce this priority. Call out any single factor that dominated (for example, a near-zero reachability cancelling a Critical, or an Active secret jumping the queue).

## Step 6 - Action and reason

- **Action:** <fix now / fix on a timeline / mitigate then fix / dismiss / close>
- **If closing or dismissing, the exact GitHub reason:**
  - Secret scanning: <Revoked / False positive / Used in tests / Won't fix>
  - Dependabot: <A fix has already been started / No bandwidth to fix this / Risk is tolerable to this project / This alert is inaccurate / Vulnerable code is not actually used>
  - Code scanning: <False positive / Won't fix / Used in tests>
- **Justification for that reason over the alternatives:** <one or two sentences, with the evidence you checked>
