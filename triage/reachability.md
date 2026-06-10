# Reachability

Reachability asks: **does the vulnerable code actually run, and can untrusted input get to it?** It is the strongest single filter you have when a queue is full of dependency alerts, because a huge share of dependency vulnerabilities sit in code your application never calls.

## The two questions of reachability

1. **Is the vulnerable code path executed at all?** A flaw in a function your app never imports or calls is not reachable. A flaw in a code path that runs on every request is highly reachable.
2. **Can attacker-controlled input flow into that path?** Even if the code runs, the flaw only matters if input an attacker can influence reaches the vulnerable spot. CodeQL makes this explicit by showing a **data-flow path from source (untrusted input) to sink (the dangerous operation)**.

If the answer to both is yes, treat it as reachable and dangerous. If the vulnerable function is never invoked, reachability is effectively zero and priority drops hard.

## Direct, transitive, runtime, and dev dependencies

- **Direct dependency** - your code requires it explicitly. More likely you call the vulnerable parts.
- **Transitive dependency** - pulled in by something else. Often you never touch the vulnerable function directly.
- **Runtime dependency** - ships and runs in production. Reachable by real traffic.
- **Development or build dependency** - test runners, linters, bundlers. Not exposed to production traffic, so far less reachable by an external attacker.

A Critical flaw in a transitive, dev-only package whose vulnerable function you never call is one of the lowest-priority things in your queue, even though the label screams Critical.

## How CodeQL expresses reachability

For first-party code, CodeQL does the reachability analysis for you. Each alert shows:

- a **source** - where untrusted data enters (an HTTP parameter, a file, a header),
- a **sink** - the dangerous operation (a SQL query, a shell command, an HTML write),
- and the **path** connecting them.

If CodeQL can draw an unbroken path from source to sink with no sanitisation, the flaw is reachable **and** exploitable in your code. That is exactly the confirmation step in incident 003.

## How it changes the response

| Reachability                                              | Response                                                       |
| -------------------------------------------------------- | ------------------------------------------------------------- |
| Runtime path, attacker input reaches the sink            | High priority. Fix promptly.                                  |
| Code runs, but only with trusted internal input          | Real, but lower urgency; still schedule a fix.                |
| Vulnerable function never called                          | Low priority. Candidate for an honest dismissal.              |
| Dev or build-only dependency, never in production         | Lowest priority. Patch on the normal maintenance cadence.     |

## Honest dismissal when not reachable

When you have genuinely confirmed the vulnerable code is not used, Dependabot gives you the dismissal reason **Vulnerable code is not actually used**. Use it only when you have actually checked - not as a shortcut to clear the queue. Record how you confirmed it (for example, the function is not in your call graph, or the package is dev-only). This is the disciplined version of "it does not apply to us".

## Where it shows up in the incidents

- Incident 002: deciding whether the parser's vulnerable function is on a live, attacker-reachable path.
- Incident 003: CodeQL's source-to-sink path is the reachability proof.
- Incident 004: reachability is how you melt 412 alerts down to the handful that run in production with attacker input.
