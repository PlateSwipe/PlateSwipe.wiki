## Step-by-Step Guide for Feature Development with Git

### 1. **Clone the repository**
If you haven't done so already, start by cloning the repository locally:

```bash
git clone https://github.com/your-organization/your-repo.git
cd your-repo
```

Ensure you are in the project directory.

---

### 2. **Create a new branch for the feature**
Before starting your work, create a new local branch. Use this naming convention for your branches:

`<type>/<feature-description>`

- **type**: Can be "feature", "fix", "chore", etc.
- **feature-description**: A short and clear description of what you’re working on.

Example:

```bash
git checkout -b feature/add-google-authentication
```

---

### 3. **Check that you’re on the right branch**

Before starting to code, make sure you are on the correct branch:

```bash
git branch
```

This will list all local branches, and the active branch will have an asterisk (*) next to it.

---

### 4. **Work on the feature**
Modify the code, add files, or make changes according to the feature you're developing.

---

### 5. **Commit regularly**
Make regular commits to save your progress. Here’s how:

1. **Add modified files**:

   ```bash
   git add .
   ```

   Or add specific files:

   ```bash
   git add path/to/file
   ```

2. **Make a commit** with a descriptive message using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format:

   ```bash
   git commit -m "feat: add Google authentication"
   ```

   Use types like `feat`, `fix`, `chore`, etc., to describe the type of commit.

---

### 6. **Push the branch to GitHub**
Once your changes are ready, or after several commits, push your branch to the remote repository:

```bash
git push -u origin feature/add-google-authentication
```

Explanation:
- `-u origin`: Links this branch to the remote repository.
- `feature/add-google-authentication`: Is the name of your local branch, which will be pushed to GitHub.

---

### 7. **Create a Pull Request (PR)**
1. Go to the GitHub repository through the web interface.
2. GitHub will automatically suggest creating a **Pull Request (PR)** for the branch you just pushed.
3. Click on **Compare & pull request** to start the PR.

   **Note**: Ensure you are comparing **your branch** with the `main` or `develop` branch (depending on your workflow).

4. Fill in the details of the PR:
   - **Title**: Short and precise (similar to your commit message).
   - **Description**: Detail the changes you made. Mention any issues or tasks resolved (e.g., `Fixes #123`).
   - **Assign reviewers**: Choose team members to review your code.
   - **[Pull Request Template](https://github.com/PlateSwipe/PlateSwipe/blob/main/.github/PULL_REQUEST_TEMPLATE.md)**
  

5. Click **Create Pull Request**.

---

### 8. **Review and Feedback**
Wait for the reviewers to provide feedback and approve your changes. If changes are requested:

1. Make the changes locally on the same branch.
2. Commit and push the changes:

   ```bash
   git add .
   git commit -m "fix: apply code review feedback"
   git push
   ```

New commits will automatically be added to the existing PR.

---

### 9. **Merge the PR**
Once the PR is approved:

1. Either you or a reviewer with the necessary permissions can merge the PR.
2. Use the **Squash and merge** option (if recommended by the team) to keep a clean commit history.

---

### 10. **Clean up your local branches**
After the PR is merged, you can delete your local branch:

```bash
git checkout main  # Switch back to the main branch
git pull origin main  # Update your main branch
git branch -d feature/add-google-authentication  # Delete the local feature branch
```

---

### Key Commands:

```bash
# Create and switch to a new branch
git checkout -b feature/feature-name

# Add changes and commit
git add .
git commit -m "feat: description of the change"

# Push the branch to GitHub
git push -u origin feature/feature-name

# After review, make changes if necessary
git add .
git commit -m "fix: address feedback"
git push

# After merge, delete the local branch
git checkout main
git pull origin main
git branch -d feature/feature-name
```

---

### Documentation Location

It is recommended to document this process in the **Wiki** of the GitHub project under a section titled **Contribution Guide** or **Git Workflow**. This guide can ensure that all team members follow the same process and avoid issues related to version control.

This also improves communication and transparency about how code is developed and integrated. 
