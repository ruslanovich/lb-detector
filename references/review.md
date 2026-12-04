# Agentic code review

Apply the shared definitions, source handling, evidence standards, and reporting rules in [SKILL.md](../SKILL.md). Conduct an independent investigation of the implementation. Choose an exploration order and tools suited to the project. Keep enough reasoning to evaluate each finding; do not require a correctness-proof document for the entire review.

## Direct the investigation

Start from the requested scope and primary project materials. Identify the responsibilities, observable behavior, and interactions relevant to the user's goal. Use a brief reconnaissance to choose a finite investigation plan under the shared planning rules. Connect each selected question to that original scope. Follow dependencies needed to resolve a selected question, and record deferred directions explicitly.

## Form and challenge hypotheses

Read the implementation and develop hypotheses about violations of expected behavior. For each serious candidate, state the expected property, its basis, the suspected violation, and the conditions that could produce it. Keep inferred intent distinguishable from established requirements.

Trace a concrete path from an actual entry point to the suspected violation. Inspect relevant callers, callees, state changes, and dependency contracts. Establish the conditions required along that path instead of assuming that a suspicious local operation is reachable in the proposed context.

Actively seek evidence that would defeat the hypothesis. Check whether another component, a valid precondition, or an established environmental guarantee prevents the proposed violation. Revisit documentation or narrow the property when new evidence changes its interpretation. Preserve uncertainty where a decisive condition remains unknown.

## Test candidates

Choose the smallest sufficient check that addresses the decisive uncertainty. Combine source analysis with execution when execution adds useful evidence. Exercise the project's implementation and preserve the relevant dependency behavior under the shared verification rules. Develop a concrete reproducer when feasible.

Compare the observed or established behavior with the justified expectation. Use the result to confirm, revise, reject, or retain the candidate for further verification. Investigate whether a discrepancy invalidates the assumed property before treating it as a program defect. Keep attempted checks and their outcomes distinct from the finding's status.

Stop expanding validation once the relevant uncertainty is resolved. Retain material unresolved candidates with the specific missing evidence and the reason the check remains incomplete.

## Close the pass

Save a concise result using the shared report contract. Include supported findings, material unresolved candidates, evidence and reproducer references, the plan's completion state, actual coverage, and remaining questions. Preserve the review's own conclusions and materials for any later handoff. Describe limits against the original scope even when the selected plan is complete.
