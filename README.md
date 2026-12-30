# Assignment: GitHub Branching, Pull Requests & AI Code Review

- **Topic:** Git, GitHub and Pull Request Workflow
- **Submission:** Public GitHub repository link

## 1. Objective

In this assignment, you will practice a collaborative GitHub workflow, from creating a repository to opening a pull request, receiving an AI code review, and merging changes into a protected default branch.

By the end of this assignment, you should be able to:

- Create and manage a public GitHub repository.
- Work with feature branches instead of committing directly to the default branch.
- Follow the Conventional Commits specification.
- Use a pull request template.
- Configure default branch protection.
- Integrate an AI code reviewer and address its feedback.

## 2. Assignment requirements

### Step 1: Create a public GitHub repository

- Create a new repository on your GitHub account.
- Set the repository visibility to Public.
- Choose a meaningful repository name.
- Use `main` as the default branch.

  ```bash
  git clone git@github.com:shahedhossain/ostad-devops-16-module-03.git
  git branch       -M main
  ```

- Add exactly three project files to the repository. GitHub configuration files required for this assignment are additional and do not count toward the three project files.
- Make sure each project file contains meaningful content.

  ```bash
  cat << TXT | tee ./project-file-01.txt >/dev/null
  project-file-01.txt content here
  project-file-01.txt content here
  project-file-01.txt content here
  TXT
  ```

  ```bash
  cat << TXT | tee ./project-file-02.txt >/dev/null
  project-file-02.txt content here
  project-file-02.txt content here
  project-file-02.txt content here
  TXT
  ```

  ```bash
  cat << TXT | tee ./project-file-03.txt >/dev/null
  project-file-03.txt content here
  project-file-03.txt content here
  project-file-03.txt content here
  TXT
  ```

  ```bash
  cat << TXT | tee ./.gitignore >/dev/null
  # idea
  .idea
  *.iws
  *.iml
  *.ipr
  
  # logs
  *.log
  
  # build
  target/
  build/
  dist/
  
  # vs code
  .vscode
  TXT
  ```

### Step 2: Follow Conventional Commits

Use the Conventional Commits format for all commits you create during this assignment.

Requirements:

- Use an appropriate commit type.
- Write a short, meaningful description of the change.
- Follow the same convention for both the initial project commits and subsequent changes.

  ```bash
  git add project-file-01.txt
  git commit -m 'feature-01| Implemented'
  ```

  ```bash
  git add project-file-02.txt
  git commit -m 'feature-02| Implemented'
  ```

  ```bash
  git add project-file-03.txt
  git commit -m 'feature-03| Implemented'
  ```

  ```bash
  git add .gitignore
  git commit -m 'git ignore added'
  ```

  ```bash
  git add README.md
  git commit -m 'readme added'
  ```

  ```bash
  git push -uf origin main
  ```

### Step 4: Create a pull request template

Create a pull request template in the appropriate GitHub repository configuration directory.

The template must include sections for:

- Summary of changes
- Reason for the changes
- Testing or verification
- Review checklist
- Verify that the template automatically appears when you open a new pull request.

### Step 5: Create a feature branch and make changes

Create a new branch from main.

- Give the branch a meaningful name.
- Modify at least one of the three existing project files.
- Commit your changes using Conventional Commits.
- Push the feature branch to GitHub.
- Do not commit the feature changes directly to main.

  ```bash
  git checkout    main
  git checkout -b feature-04-implement-project-feature-04
  ```

  ```bash
  cat << TXT | tee ./project-file-04.txt >/dev/null
  project-file-04.txt content here
  project-file-04.txt content here
  project-file-04.txt content here
  TXT
  ```

  ```bash
  git add project-file-04.txt
  git commit -m 'feature-04| Implemented'
  git push origin feature-04-implement-project-feature-04
  ```

### Step 6: Configure AI code review

Integrate an AI code review tool that can review GitHub pull requests.

- Configure the tool for your public repository.
- Ensure it reviews the changes in your pull request.
- The AI review must appear as a comment or review within the pull request.
- Read the feedback and address any relevant suggestions.
- If you make further changes, commit and push them to the same feature branch using Conventional Commits.

### Step 7: Open and complete the pull request

Open a pull request from your feature branch into main.

- Use a meaningful PR title following Conventional Commits.
- Complete every applicable section of the pull request template.
- Verify that the changed files are visible in the Files changed tab.
- Ensure the AI review is visible in the pull request.
- Address relevant review feedback before merging.
- Merge the pull request through GitHub once the requirements are satisfied.

## 3. Submission instructions

Submit only your public GitHub repository link.

The repository must be accessible without requesting permission. Keep the pull request history and AI review comments available so that the instructor can verify your work.