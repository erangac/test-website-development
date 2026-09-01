---
name: clickup-task-implementation
description: Implement a ClickUp task end to end. Retrieve the task requirements, create a feature branch using the ClickUp task ID, implement the task following the project's existing rules, validate the changes, commit and push the branch, create a detailed pull request, and update the ClickUp task with the branch and pull request.
---

# ClickUp Task Implementation

Implement a ClickUp task from requirement through pull request.

The project's existing Cursor rules are the source of truth for:

- Architecture
- React
- TypeScript
- Coding standards
- Testing
- Security
- Accessibility
- Project specific conventions

Do not duplicate or override those rules in this skill.

---

## 1. Get the ClickUp Task

The user must provide a ClickUp task ID.

Examples:

    Implement ClickUp task 86eyqfrju

    Work on ClickUp task 86eyqfrju

Extract the ClickUp task ID from the user's request.

Use the available ClickUp integration to retrieve the task.

Read:

- Task name
- Description
- Acceptance criteria
- Priority
- Status
- Comments
- Relevant custom fields

If the task cannot be retrieved, stop and report the problem.

Do not guess missing requirements.

---

## 2. Understand the Task

Read the complete task description and acceptance criteria.

Determine:

- What needs to be changed
- Expected behavior
- Acceptance criteria
- Important constraints
- Potential dependencies

Inspect the existing codebase before making changes.

Look for existing implementations related to the task.

Follow the project's existing Cursor rules.

Do not introduce new patterns when an existing project pattern already solves the requirement.

---

## 3. Check Git State

Before creating the branch, run:

    git status

If there are existing uncommitted changes:

- Do not overwrite them.
- Do not discard them.
- Do not include them in the task commit unless they belong to this task.
- Inform the user if they may interfere with the implementation.

---

## 4. Create the Feature Branch

Create the branch using exactly:

    feature-<clickup-task-id>

Example:

    feature-86eyqfrju

If the branch already exists:

- Check its status.
- Reuse it if appropriate.
- Do not delete it.
- Do not overwrite its existing work.

The branch must contain the ClickUp task ID.

---

## 5. Implement the Task

Implement the ClickUp task according to:

1. ClickUp requirements
2. Acceptance criteria
3. Existing project architecture
4. Existing Cursor rules
5. Existing codebase patterns

Before creating new code, search for reusable existing functionality.

Avoid unrelated refactoring.

Do not modify unrelated functionality.

Do not introduce new dependencies unless required by the task.

---

## 6. Tests and Validation

Add or update tests required by the implementation.

Follow the project's existing testing rules.

Determine the available commands from `package.json`.

Run the appropriate validation commands, such as:

    npm run lint

    npm run typecheck

    npm test

    npm run build

Only run commands that exist in the project.

If validation fails:

1. Determine whether the failure was caused by the implementation.
2. Fix the issue when appropriate.
3. Run validation again.

Do not suppress errors simply to make validation pass.

If a failure is unrelated to the task, document it.

---

## 7. Review the Changes

Before committing, inspect:

    git status

    git diff

Verify that:

- The implementation satisfies the acceptance criteria.
- Tests are included where required.
- No unrelated files are included.
- No secrets or credentials are committed.
- The implementation follows the project's existing rules.

---

## 8. Commit

Only stage files belonging to this task.

Avoid blindly using:

    git add .

unless all changed files have been reviewed.

Create a meaningful commit.

Preferred format:

    feat: <short description> [<clickup-task-id>]

Example:

    feat: add customer onboarding validation [86eyqfrju]

Follow the project's existing commit convention if one exists.

---

## 9. Push the Branch

Push:

    feature-<clickup-task-id>

to the configured remote repository.

Set the upstream branch when required.

Verify that the push completed successfully.

---

## 10. Create Pull Request

Create a pull request from:

    feature-<clickup-task-id>

to the repository's normal target branch.

Determine the target branch from the repository configuration or existing project convention.

Do not assume `main` if the project uses another branch.

The PR should be detailed and contain:

# Summary

Explain what was implemented.

# ClickUp Task

Task ID: <clickup-task-id>

Task: <task-name>

# Changes

Describe the important changes.

# Acceptance Criteria

List the acceptance criteria and indicate how they were addressed.

# Testing

List the tests and validation performed.

Example:

- Unit tests: Passed
- TypeScript: Passed
- Lint: Passed
- Build: Passed

# Notes

Mention relevant assumptions, limitations, or follow-up work.

The PR title should clearly describe the change and include the ClickUp task ID.

Example:

    feat: Implement customer onboarding validation [86eyqfrju]

---

## 11. Update ClickUp

Only after the pull request has been successfully created, add a comment to the ClickUp task.

The comment must include:

- Implementation status
- Branch name
- Commit
- Pull request title
- Pull request URL
- Short implementation summary
- Validation status

Use this format:

    Implementation completed.

    Branch:
    feature-86eyqfrju

    Commit:
    <commit hash>

    Pull Request:
    <PR URL>

    Summary:
    <short summary>

    Validation:
    - Tests: Passed
    - TypeScript: Passed
    - Lint: Passed
    - Build: Passed

Do not add the comment until the PR exists.

Do not fabricate the PR URL, commit hash, or validation results.

---

## 12. Final Response

After completion, report:

### ClickUp Task

<task ID> - <task name>

### Branch

<branch name>

### Commit

<commit hash>

### Pull Request

<PR URL>

### Validation

- Tests: <result>
- TypeScript: <result>
- Lint: <result>
- Build: <result>

### ClickUp

Comment added successfully.

---

# Failure Handling

If a critical step fails:

- Do not claim the task is complete.
- Do not fabricate results.
- Preserve the implementation changes.
- Do not discard user changes.
- Clearly identify the failed step.

If implementation succeeds but the PR cannot be created:

Report the branch and commit and explain the PR failure.

If the PR succeeds but the ClickUp comment fails:

Report the PR URL and explain that the ClickUp update failed.

Do not retry destructive operations automatically.

---

# Safety

Never:

- Run `git reset --hard`
- Delete user changes
- Force push
- Commit secrets
- Commit `.env` files containing secrets
- Disable project validation
- Merge the pull request
- Close the ClickUp task
- Delete branches
- Modify unrelated functionality

unless explicitly requested by the user.

Never fabricate:

- ClickUp requirements
- Acceptance criteria
- Commit hashes
- Test results
- Branch names
- Pull request URLs

Only report information obtained from actual tools or commands.

---

# Definition of Done

The task is complete only when:

1. ClickUp task was retrieved.
2. Requirements were understood.
3. Feature branch was created or reused.
4. Implementation was completed.
5. Required tests were added or updated.
6. Validation was performed.
7. Changes were committed.
8. Branch was pushed.
9. Pull request was created.
10. ClickUp task was updated with the branch and PR.