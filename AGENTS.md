# Implementation and tracking protocol

The current deliverables are plans and issue backlogs. Implementation begins when the user activates a project. One active project receives the 16-hour weekly budget; all other plans remain queued. Relative months begin at activation, not repository creation. A public planning repository does not count as a functional release.

## Model roles

GPT-6 Astra with high reasoning effort designs the architecture and execution plan. GPT-6 Luna with medium reasoning effort maintains GitHub tracking. GPT-6 Luna or GPT-5.6 with medium reasoning effort can implement bounded issues once implementation is requested. Escalate changes to the product scope, dataset rights, evaluation protocol, architectural interfaces, or budget to an Astra design review; routine coding choices stay with the implementer.

## Starting an issue

1. Read README.md, docs/EXECUTION_PLAN.md, and planning/backlog.json in the selected repository. Check the linked GitHub Project for the current status and any newer issue discussion.
2. Select an issue only after every dependency named in `planning/backlog.json` is accepted and closed, and GitHub shows no open native `Blocked by` issue. `Todo` alone is not eligibility. If either source disagrees, stop and reconcile the graph before claiming work.
3. For an epic, execute its listed child slices as ordered, bounded checkpoints inside the parent issue. Record the command, result, artifact and hours for each slice before the next; the parent owns the full estimate and remains open until all slices pass. These internal slices are not extra GitHub issues or extra budget. If a slice lacks a testable finish, mark the epic Blocked with the precise decision needed. Create tracked sub-issues only when explicitly requested; then transfer, rather than duplicate, the parent's estimate and reconcile the backlog before coding.
4. Claim only one implementation issue portfolio-wide in GitHub Projects. Branch from the current default branch and preserve unrelated work.
4. Follow the issue's steps and output contract. Public datasets with existing annotations are permitted when their licenses fit. Generate new synthetic labels automatically. Manual data collection, labeling, or per-example curation is outside scope. Inspecting failures and obtaining workflow feedback are permitted, but do not silently turn them into a labeling dependency.

## Completing an issue

1. Run the meaningful validations listed in its acceptance criteria and record commands, versions, inputs, and observed results. Distinguish synthetic, public real-data, and customer-workflow evidence.
2. Open a pull request when a code change is ready for review. Link the issue and include evidence. Creating an issue or writing a plan is not completion of its future implementation work.
3. Move the issue to `In Review` when its PR and evidence are ready. A reviewer other than its implementer must accept the criteria before it is closed and marked `Done`. For an epic, review every listed slice before closing the parent; this unlocks downstream work. Put a blocked item in `Blocked` with the missing dependency, owner and next feasible action; leave dependents queued.
4. Update provenance and licensing records when dependencies, model weights, or datasets change. A non-commercial benchmark needs explicit permission before use in commercial development or evaluation.
5. At each milestone, record used hours, results, remaining risk, and the continue/reduce/stop decision. Re-estimate downstream work against the remaining budget.

## Tracking state

Use GitHub issues and Projects for live execution status; keep stable task IDs and technical scope in planning/backlog.json. Capture accepted scope changes in both with a linked decision record. Use gh to inspect issues, milestones, and project items before creating anything, preventing duplicates. Credentials belong in the platform's secret store, never in issue bodies or files. Plans and publication do not authorize paid infrastructure, purchases, or messages to external people.

Recurring tracking is not configured by this setup. On a future tracking run, reconcile GitHub state, update only evidence-supported progress, and report a concise next-action list.
