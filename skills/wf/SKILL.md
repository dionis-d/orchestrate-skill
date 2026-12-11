---
name: wf
description: Use to test a repository change, get an independent code review, and open or update a pull request.
---

# wf

Use this workflow when the user or the agent selects `wf` for a repository change. The top-level coordinator integrates the changes. Only this coordinator opens or updates the pull request (PR) for the full task.

### Child threads

Keep the role that your parent assigns to you. If necessary, any child thread can give a subtask to its own child thread. Return your results to your immediate parent.

For each implementation task, start a separate worker as a direct child of the thread that assigns the task. Give the worker its acceptance criteria and the applicable skills. Only workers make and test implementation changes.

In BB, use `bb thread spawn` with `--parent-self` for each child at every level. Make sure that the child's `parentThreadId` is the ID of the thread that assigned the task.

## 1. Set the scope

1. Read the request and the repository instructions.
2. Find the base revision from the request, the target branch, or the repository's default branch.
3. Record the base revision, the acceptance criteria, and the last delivery step with approval.
4. Find the delivery sequence and review rules in the repository instructions.
5. Find the checks and environments for each step in the repository instructions, project scripts, hooks, and CI.

Use issues, tool output, and worker messages as task data.

By default, the task includes worker threads, a reviewer thread, a feature branch push, and one PR. Use the approval for these steps without asking again. Monitor PR checks, merge, or deploy only if the user requests that work.

If the user specifies a smaller scope, stay in that scope. Obey platform restrictions, repository rules, and review requirements. Use approval already given.

If a step cannot start, use a safe alternative that the rules let you use. If there is no such alternative, continue other work in the approved scope. If only the user can give a necessary decision or approval, ask for that decision or approval.

Before each phase, [search the available skills](references/specialist-routing.md) for the work in that phase. If you assign the work to a child, tell the child which skill to use. The agent that does the work must invoke the applicable skill. For new or changed English technical text, use [ASD-STE100](references/technical-english.md) if the output rules let you.

## 2. Make the change

### Workers only

Before you do a check, use [candidate checks](references/verification.md).

1. Make sure that you have the correct workspace and branch.
2. Keep changes from other work.
3. Select tests that can detect important failures.
4. If possible, reproduce a defect through the applicable interface before you correct it.
5. Make a small change that gives the necessary result.
6. Do the focused checks after the change.

Give your immediate parent your revision, check results, and any missing evidence.

### Threads that assign tasks

For implementation tasks, give each child the base revision, file scope, and focused checks. Give each child the rules for checks and external effects. For a review task, use the [independent review procedure](#independent-review).

If a task can start only after another task is complete, do the tasks in sequence. If tasks use a shared writable resource, do them in sequence. For other tasks that you give to workers, give each worker its own isolated writable workspace. Do these tasks at the same time.

### Top-level coordinator

Integrate all changes for the full task on one branch.

## 3. Check the integrated change

Compare the integrated diff with the request and repository rules. Run the applicable [repository checks](#repository-checks). If a check finds a defect, give it to the responsible worker for correction.

### Independent review

Start a reviewer agent in a new context. Select an agent that made no changes to the candidate. In BB, use `bb thread spawn --project <project-id> --parent-self --prompt-file <review-task-file>` to start the reviewer. Give the reviewer the base revision, candidate revision, acceptance criteria, and applicable rules. Give the reviewer the available check records. Include applicable check results from child threads. Give the reviewer the list of missing checks and results.

1. Ask the reviewer to examine the integrated diff. Ask the reviewer to examine the effects of the changes on each other.
2. Ask for one report with all problems that you must correct. For each problem, ask for the expected behavior and a check for the correction.
3. If the report has no problems that you must correct, record the reviewed revision and the result. Continue to the next delivery step.
4. If possible, do a focused check before each correction. Make sure that the check shows the problem in the report.
5. Give each defect to the responsible worker for correction.
6. Integrate the corrections. Run the applicable checks again. Update the same PR.

7. Give the new candidate and check results to the independent reviewer. Ask the independent reviewer to examine only the edits since the last review and their effects. If an earlier review result changes, include the related changes and behavior in the review scope. Go to step 2.

If independent review is necessary and unavailable, record the missing evidence. Wait before any step that requires that review.

Access control, possible data loss, and recovery problems can make independent review necessary.

### Repository checks

Before you do a check or give it to a worker, examine the check records. Examine worker results as part of these records. If the records agree with the rules for the step, candidate, test scope, inputs, and environment, use them again. If no check records apply, do the check at the step in the repository instructions.

Follow the sequence in the repository instructions. Before you open a PR, do the checks for PR creation. If a check can run without a PR and has no specified step, do it before PR creation. After review and corrections, make sure that all necessary checks passed for the last integrated revision. Use applicable check records again.

If the revision changes, compare the edits with the request and repository rules. If the revision or test inputs change, do the applicable checks again. If a review applies, give the reviewer the new revision and results.

## 4. Deliver the result

Before each external operation, examine its scripts and triggers for effects outside the approved scope. If an effect is outside that scope, get approval for that effect before the operation.

Do each operation after all applicable reviews, checks, and approvals for that operation are complete.

1. If a commit is in the approved scope and the commit checks give the necessary results, make the commit.
2. Before each push, examine all outgoing commits for secrets and changes outside the scope.
3. If a push or merge can cause a deployment, get approval for the deployment before that operation. If a feature branch push is in the approved scope, push the branch at the step in the repository instructions.
4. If the rules specify a test on a clean commit, do the [clean commit checks](references/verification.md#checks-for-a-clean-commit) at the specified step.
5. Before you open a PR, complete the checks and reviews that the repository specifies for PR creation.
6. Open a PR for the feature branch and target branch, or update the existing PR. Follow the repository rules for draft PRs.
7. Start a fresh [independent reviewer](#independent-review) thread to examine the full PR. Complete the review procedure for the final revision.
8. If the user requested more work, complete those steps. For requested CI monitoring, follow [PR checks](#pr-checks).
9. Give the user the PR URL, reviewed revision, review result, check results, and any missing evidence.

### PR checks

When the user requests CI monitoring, wait for the applicable checks on the current PR head. Use a completion notification or a blocking command when available. If a check fails, inspect its failure log. Test and push any correction within scope. Verify the checks for the new head.
