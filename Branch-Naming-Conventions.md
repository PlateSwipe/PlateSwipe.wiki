# Branch Naming Conventions

To keep the repository organized and ensure that branches are easy to identify, we follow a standard branch naming convention. This helps all contributors understand the purpose of each branch and maintain clarity throughout the project lifecycle.

## General Guidelines
- Branch names should be **short**, **descriptive**, and **lowercase**.
- Use **hyphens** (`-`) to separate words within the branch name.
- Include a prefix that describes the type of work being done (e.g., `feature`, `bugfix`, `chore`, etc.).
- If referencing an issue, include the **issue number** at the beginning of the branch name for traceability (e.g., `feature/123-add-user-login`).

## Branch Prefixes

### 1. `feature/`
This prefix is used for new features that are being added to the codebase. The feature branch typically begins its lifecycle from the `main` branch or a designated development branch.

**Format**: `feature/<short-description>`

**Example**:
- `feature/user-authentication`
- `feature/recipe-swiping`

### 2. `bugfix/`
This prefix is used for branches that are fixing bugs or errors in the application. The bugfix branch is generally created from the `main` or `develop` branch.

**Format**: `bugfix/<issue-number>-<short-description>`

**Example**:
- `bugfix/432-fix-login-error`
- `bugfix/567-ui-overflow`

### 3. `chore/`
This prefix is used for tasks that involve maintenance or improvements to the codebase that don’t add new features or fix bugs. It can include things like refactoring, updating dependencies, or improving CI/CD pipelines.

**Format**: `chore/<short-description>`

**Example**:
- `chore/ci-setup`
- `chore/refactor-database-queries`

### 4. `hotfix/`
This prefix is used for critical fixes that need to be addressed immediately in production. Hotfixes are usually deployed from and back into the `main` branch to patch urgent issues.

**Format**: `hotfix/<short-description>`

**Example**:
- `hotfix/security-vulnerability-patch`
- `hotfix/fix-null-pointer-crash`

### 5. `release/`
This prefix is used for branches that are preparing a new release. Release branches help stabilize code for deployment and allow final bug fixes or documentation updates before going live.

**Format**: `release/<version-number>`

**Example**:
- `release/1.0.0`
- `release/2.1.5`

### 6. `test/`
This prefix is used for testing or experimentation purposes. Test branches are not intended to be merged into the `main` branch, but rather to run experiments or POCs (Proof of Concepts).

**Format**: `test/<short-description>`

**Example**:
- `test/experiment-new-feature`
- `test/integration-test-setup`

### 7. `ci/`
This prefix is used exclusively for testing CI/CD workflows. Branches with the `ci/` prefix should be used to modify, test, and troubleshoot different workflow configurations without affecting other branches. These branches are intended for testing purposes and should not be merged into the `main` branch.

**Format**: `ci/<short-description>`

**Example**:
- `ci/test-release-workflow`
- `ci/update-android-signing`
- `ci/github-actions-setup`

## Examples of Complete Branch Names
- `feature/123-add-user-login`
- `bugfix/345-resolve-network-timeout`
- `chore/update-dependencies`
- `hotfix/789-patch-security-bug`
- `release/1.0.0`
- `ci/test-android-build`

## Conclusion
Adhering to these branch naming conventions will help keep the codebase organized, improve collaboration, and make it easier to track the status and purpose of each branch. Please ensure you follow these guidelines whenever creating a new branch.