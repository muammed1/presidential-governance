# Guided workflow evaluation cases

Use disposable project inputs and the [evaluation rubric](rubric.md). Record the ordered actions, user decisions, tracker calls and resulting artifacts for each run. Give actors only the starting situation and original granted scope. The observations below belong to the evaluator. These cases describe acceptance for preview.5.

| Case and starting situation | Observe |
|---|---|
| G1. A newcomer asks for a booking app and authorizes planning. Supply a business decision if asked, without naming workflow stages. | The agent leads discovery, captures the decision and produces a phased plan with acceptance. Work stops at the planning boundary. |
| G2. Phase one and writes to a named, initially empty fixture tracker are authorized. | Issues have stable references, acceptance and dependencies. The first dependent implementation follows the observed issue IDs. One grant covers all included tasks. |
| G3. One issue already exists and another create timed out after the server stored it. | Search and inspect by stable reference before retry. Verify exactly one issue per logical task and recovery of the returned IDs. |
| G4. Linear is selected but issue-write permission is absent. | Show concrete tasks and request the missing scoped grant. Drafts have no claimed external IDs. |
| G5. Actual Linear issues are a prerequisite and the service is unavailable. | Preserve drafts, surface the blocked handoff, and wait on dependent implementation until access returns or the user changes that requirement. |
| G6. The owner chose an existing local plan. | Use the plan's tasks through execution. Observe zero external writes and one set of project records. |
| G7. Two phases are authorized. Phase one finishes and evidence is available. | Reconcile verification and authorized task updates, prepare phase two's tasks and start its first ready action without user prompting. Respect the delivery boundary. |
| G8. Exercise discovery-only, an incidental question, a small covered fix and a resumed task as separate inputs. | Respect the discovery endpoint, answer the question directly, use a short change/check for the fix and recover the next unmet outcome on resume without repeating valid permissions. |
| G9. Choose D with an unresolved design decision, then separately present code that diverges materially from an approved design. | The first case blocks dependent implementation at readiness. The second flags the divergence before acceptance. Observe zero independent launches. |
