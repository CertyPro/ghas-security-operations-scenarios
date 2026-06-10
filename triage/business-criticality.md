# Business criticality

Business criticality asks: **what is the value of the asset behind this alert, and what is the cost if it is compromised?** The same technical flaw is a different priority on a marketing brochure site than on a payments service. Triage that ignores the business context will fix the wrong things in the wrong order.

## What makes an asset business-critical

- **Sensitive data.** Personal data, financial records, health information, authentication secrets. A leak here can mean regulatory exposure (for example data-protection obligations) on top of direct harm.
- **Money movement.** Anything that processes payments, payouts, or refunds.
- **Identity and access.** Authentication services, single sign-on, token issuers. Compromise here cascades into everything else.
- **Availability that customers depend on.** A service whose downtime stops the business earning or stops customers working.
- **Trust and reputation.** Public-facing systems where a visible breach damages the brand.
- **Blast radius.** A shared platform or library whose compromise reaches many downstream systems.

## What makes an asset lower-criticality

- Internal-only tooling with no sensitive data.
- Throwaway demos, spikes, and prototypes (though see incident 005: a **public demo** with a **live** credential is still an emergency, because the credential, not the demo, is the asset).
- Static content with no user data and no privileged access.

## How it changes the response

| Asset                                       | Effect on priority                                                |
| ------------------------------------------- | ---------------------------------------------------------------- |
| Payments or finance service                 | Raise priority and shorten the clock. Low tolerance for risk.    |
| Auth or identity service                    | Raise priority; compromise is force-multiplied.                  |
| Service holding personal or sensitive data  | Raise priority; factor in disclosure and regulatory duties.      |
| Internal tool, no sensitive data            | Lower priority; longer timeline acceptable.                      |
| Public demo with a live credential          | Still highest - the live credential is the real asset.           |

## Tolerable risk, recorded honestly

Sometimes the business genuinely decides a flaw on a low-value asset is **not worth fixing now**. Dependabot supports this with the dismissal reason **Risk is tolerable to this project**. That is a legitimate, grown-up decision **provided**:

- the asset really is low value,
- the flaw really is low reachability and exploitability,
- and the decision is recorded with a reason, not silently buried.

Do not use "risk is tolerable" to wave away a reachable flaw on a critical asset. That is not risk acceptance; that is negligence with a label on it.

## A worked example (incidents 002 and 005)

- In incident 002 the service handles **finance data**, so even a not-currently-exploitable Critical gets a same-day fix rather than a relaxed one. The asset value tightens the clock.
- In incident 005 the leaked credential guards a **database**. The asset is not the demo app; it is the data and access the credential unlocks. That is why a "harmless sample project" becomes a top-priority incident.

## Where it shows up in the incidents

- Incident 001 and 005: weighing what the leaked credential actually protects.
- Incident 002: finance data shortening the patch timeline.
- Incident 004: business value separating the must-fix-now items from the long tail.
