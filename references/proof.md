# Informal correctness proofs

Apply the shared planning, source-quality, evidence, and reporting rules in [SKILL.md](../SKILL.md).

## Independent proof pass

1. **Connect the plan to the assigned scope.** Map the original scope to the main responsibilities and scenarios of its components. For each material part, identify selected properties or explain why it remains outside the current investigation. Keep this outline in the proof document.

2. **State and ground each property.** Record its precise claim, conditions of applicability, and source or reasoning supporting the expected behavior. Preserve user-supplied conditions. Establish separately why the property is required and whether the implementation satisfies it. Keep uncertainty about the requirement explicit; a counterexample to an unsupported expectation may invalidate that expectation. Include only definitions needed to understand the argument.

3. **Build an argument tied to the implementation.** Break the property into necessary intermediate claims. Explain how those claims jointly establish the property and connect them to concrete code and applicable component or environment guarantees. Follow dependencies needed to justify the argument. State material assumptions and identify their supporting evidence. Avoid assuming the property itself, or adding a precondition merely to exclude a suspected violation.

4. **Challenge unsupported claims and transitions.** Examine whether each necessary claim holds under the stated conditions. Search for reachable inputs, states, or action sequences that would invalidate it. Look for applicable guarantees elsewhere in the implementation that could rule out the suspected counterexample. Revisit the property's meaning when new source evidence changes its basis. Treat an unexplained step as an open question requiring investigation.

5. **Check candidate counterexamples.** Use the shared verification rules to select a sufficient check of the project implementation. Preserve the conditions on which the argument depends. Record the relevant evidence, any execution attempted, and its actual result. Use failed attempts to refine the investigation without automatically dismissing the candidate. Keep unresolved requirements, reachability, and dependency behavior visible in the conclusion.

6. **Conclude explicitly for every selected property.** State one outcome: supported under the listed assumptions; a counterexample established to the reported evidence level; or an incomplete argument. An established counterexample determines the outcome even if other claims in the correctness argument remain unresolved. Without one, keep the conclusion incomplete while a necessary claim remains unresolved. Explain which evidence supports the outcome and its limits. List unexamined properties and unfinished work separately. Produce a concise, checkable document. Apply the shared finding statuses to any resulting defect report.

## Follow-up after an authorized review handoff

1. **Start from the preserved independent result.** Accept review findings only after the coordinator authorizes the handoff. Keep the independent document as the baseline. Compare the supplied properties, assumptions, mechanisms, and evidence with your own work. Record subsequent changes in a follow-up section while retaining the original conclusions.

2. **Choose the additional work.** Prioritize properties new to the proof pass, material contradictions, unsupported assumptions, and insufficient evidence. Keep this finite follow-up plan connected to the original scope. Record additional directions and limitations through the shared planning rules. Avoid restarting a complete audit solely because another method supplied findings.

3. **Reuse sufficient evidence.** Check whether existing results apply to the relevant source version, property, and conditions. Cite adequate completed checks. Perform new investigation or execution only to resolve a concrete remaining uncertainty. Evaluate incoming claims against their evidence; agreement with the review is not itself evidence.

4. **Record the resulting changes.** Confirm, refine, or refute each investigated candidate with reasons and evidence, or retain the unresolved question. Update affected property conclusions in the follow-up section. Distinguish independently discovered results from findings received through the handoff and from additional validation. Provide these additions for final consolidation.
