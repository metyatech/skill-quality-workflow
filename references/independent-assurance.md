# Independent assurance

## Design acceptance

1. Give the test designer the original requirements, the relevant baseline,
   constraints and test entry points. Start a fresh agent without inherited
   conversation history when supported. Ask it to derive assertions before
   implementation where feasible and flag material ambiguities to the integrator.
2. Map consequential requirements to observable outcomes. Choose representative
   normal, boundary, failure and invariant cases according to their impact.
   Keep the independent cases under integrator control. If a case is wrong,
   resolve the expected behavior against the original requirement before updating it.
3. For a critical assertion whose detection is uncertain, run the check against
   known valid behavior and the reproduced defect or a targeted mutation in a
   disposable fixture. Require the expected assertion to fail for the fault.
   A syntax, runner or fixture failure leaves detection unverified.
4. Give the implementer the original requirements, owned paths and relevant
   verification commands. Keep independent fixtures outside the implementer's
   edit scope. Use actual access controls if secrecy or integrity from an
   untrusted participant is required.

## Review and repair

1. If full verification is expensive and review could change the candidate,
   use focused checks to prepare an early review before the full run. Compare
   likely rerun cost with the elapsed-time benefit of running in parallel.
   Give the reviewer the available evidence and identify pending checks.
   Reserve final PASS for review of the final candidate and its required
   verification evidence, even when early review found no issues.
2. Start a fresh reviewer without the implementation conversation. When the
   Codex spawn tool exposes a history option, select no history
   (`fork_context: false` or `fork_turns: "none"`, depending on the client).
   Provide the original requirements, baseline, candidate or exact diff, test
   obligations and observed results. The reviewer inspects the diff and evidence
   directly. A separate conversation can still share the filesystem and tools.
3. For each required gate, record the command, outcome and candidate identity.
   For a dirty candidate, use an identified diff plus any relevant untracked
   inputs. Include changed test, config or dependency inputs where relevant.
   For tests, check the runner summary for required cases and unexpected skips.
   Use the prepared integration state when the integration changes relevant inputs.
4. Report PASS, FAIL or NOT RUN against the obligations. A missing, uncertain
   or failing required check leaves acceptance open. Reuse evidence only when
   its relevant inputs and execution conditions still match.
   When a Codex wait returns on agent activity, check the reviewer's status
   and verdict. Continue waiting while the reviewer is active with a verdict
   pending. Record an unresolved review if it cannot finish.
5. Give actionable findings to the existing implementer when viable. After a
   change, rerun affected checks and ask the reviewer to recheck affected
   findings and evidence. Escalate with the evidence from failed approaches
   when a stronger role can address an impasse. Return an unresolved blocker
   when no authorized next attempt can materially improve the outcome.
