# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M  
**Department:** Department of Artificial Intelligence and Data Science  
**Institution:** Paavai College of Engineering  
**Date:** 17/12/2026 | **Day:** (DAY-04) Thursday  
**Topics Covered:** Version Control, Git & GitHub, Git Workflow, Essential Git Commands, Branching, Merging & Conflicts, Pull Requests, Issues, Forks, Actions & Pages  
**Practice Repo:** [https://github.com/vignesh-242/git-practice](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fvignesh-242%2Fgit-practice)  
**Overview:** This report documents the concepts, syntax, and practical use cases covered during 17/12/2026 of the Data Science internship. All Git commands and GitHub workflows were practiced hands-on using the repository [https://github.com/vignesh-242/git-practice](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fvignesh-242%2Fgit-practice) with step-by-step screenshots included below.

---

## 1. Why We Need Version Control & What is Git

- **Lost History:** Without version control, it is hard to know which file is the latest, what changed, and why.
- **Overwritten Work:** One wrong save can permanently erase yesterday's working code.
- **Team Collisions:** When two people edit the same file at the same time, one person's work can get erased.
- **What is Git:** Git is a free, open-source distributed version control system created by Linus Torvalds in 2005. It records complete snapshots of a project so you can view, compare, and restore any earlier version—even offline.

---

## 2. Git vs GitHub

| Feature | Git | GitHub |
| :--- | :--- | :--- |
| **What** | A version control tool | A cloud website and hosting service |
| **Where** | Runs locally on your computer | Hosted in the cloud |
| **Internet** | Not needed (works offline) | Required |
| **Job** | Track and manage code changes | Share code and collaborate with teams |

> **Analogy:** Git is the camera that takes snapshots of your project. GitHub is the shared photo album where the team stores and collaborates on them.

---

## 3. How Git Tracks Your Work & Essential Commands

Git tracks project changes through four stages:

```text
Working Folder -> (git add) -> Staging Area -> (git commit) -> Local Repository -> (git push) -> Remote Repository (GitHub)
```

You choose what goes into each snapshot—Git only saves what you stage.

| Command | What It Does |
| :--- | :--- |
| `git init` | Start tracking a new local project folder |
| `git clone <url>` | Copy a GitHub repository to your computer |
| `git status` | See what files changed and what is staged |
| `git add <file>` | Stage changes for the next commit snapshot |
| `git commit -m "msg"` | Save a staged snapshot with a descriptive message |
| `git push` | Upload only new local commits to GitHub |
| `git pull` | Download and merge remote changes to your PC |
| `git log` | Browse the repository commit history |

**What `git push` actually sends:** Git compares your local commits with GitHub (for example, local has `A-B-C-D` while GitHub has `A-B-C`) and uploads only the new commit (`D`).

---

## 4. Hands-On Practice: Creating a Folder & Pushing to GitHub

### Step 1: Verify Git Installation & Configure Identity
Verified that Git is installed on Windows 11 using PowerShell and configured global username and email so every commit is tagged with my GitHub identity.

```powershell
git --version
git config --global user.name "vignesh-242"
git config --global user.email "vigneshmla24@gmail.com"
git config --list
```

  
*Figure 1: Verifying Git version (2.56.1.windows.2) and configuring global user identity in PowerShell.*

### Step 2: Create a Local Project Folder & Python File
Created a new folder named `git-practice` inside Documents and added a sample Python file `demo.py` containing `print("Hello Git and GitHub!")` saved as All Files.

  
*Figure 2: Local "git-practice" folder containing the Python source file "demo.py" (30 bytes).*

### Step 3: Create a New Repository on GitHub
Created a new Public repository named `git-practice` under my GitHub account (`vignesh-242`) without initializing a README so the local project can be pushed cleanly.

  
*Figure 3: Newly created empty GitHub repository "vignesh-242/git-practice" with its HTTPS remote URL.*

### Step 4: Initialize Git, Stage & Make the First Commit
Opened PowerShell inside the `git-practice` folder, initialized Git tracking, checked untracked status, staged `demo.py`, verified staged status, and committed the first snapshot (commit `8d56d36`).

```powershell
git init
git status
git add .
git status
git commit -m "First commit"
```

  
*Figure 4: Initializing Git, staging "demo.py", and saving the root commit (8d56d36).*

### Step 5: Rename Branch, Connect Remote & Push to GitHub
Set the default branch name to `main`, linked the local repository to the GitHub remote URL as `origin`, pushed the commit to GitHub, and checked the commit log.

```powershell
git branch -M main
git remote add origin https://github.com/vignesh-242/git-practice.git
git push -u origin main
git log --oneline
```

  
*Figure 5: Pushing "main" to origin and verifying commit history with git log --oneline.*

### Step 6: Verify Uploaded Files on GitHub
Refreshed the GitHub repository page in the browser and confirmed that `demo.py` and its commit message `"First commit"` (`8d56d36`) are live in the cloud.

  
*Figure 6: GitHub repository displaying "demo.py" after the initial push.*

---

## 5. Practicing Branches, Pull Requests, Issues & `git pull`

A branch is an independent line of development that lets you experiment without touching the stable `main` branch. When ready, changes are merged back into `main` via a Pull Request.

### Step 7: Create a Feature Branch, Commit & Push
Created and switched to a new branch named `feature-update`, appended a new print statement to `demo.py`, committed the change (`9fa1a56`), and pushed the branch to GitHub.

```powershell
git checkout -b feature-update
Add-Content -Path demo.py -Value 'print("Added on feature branch")'
git add demo.py
git commit -m "Add feature branch message"
git push -u origin feature-update
```

  
*Figure 7: Creating "feature-update", committing changes (9fa1a56), and pushing to GitHub.*

### Step 8: Open & Merge a Pull Request on GitHub
Opened Pull Request #1 (`"Merge feature-update into main"`) to propose and review the changes from `feature-update`. GitHub confirmed there were no conflicts with the base branch, and the PR was merged into `main`.

  
*Figure 8: Pull Request #1 showing "No conflicts with base branch" ready to merge.*

### Step 9: Track Tasks Using GitHub Issues
Created Issue #2 (`"Add README documentation"`) under the Issues tab to track adding a project overview and usage instructions to the repository.

  
*Figure 9: GitHub Issue #2 created to track repository documentation.*

### Step 10: Pull Merged Changes Back to Local PC & View Branch Graph
Switched back to the local `main` branch, pulled the merged commit (`1e3ecdf`) from GitHub, and inspected the visual branch history with `git log --oneline --graph`.

```powershell
git checkout main
git pull origin main
git log --oneline --graph
```

  
*Figure 10: Pulling the merged PR to local main and displaying the commit graph.*

---

## 6. Merging Conflicts & Additional GitHub Features

### Resolving Merge Conflicts
When two branches modify the exact same line of a file, Git pauses the merge and marks the conflict inside the file:

```text
<<<<<<< HEAD
color = "blue"
=======
color = "red"
>>>>>>> feature
```

1. **Open the file:** Locate the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
2. **Choose the right code:** Keep one version or combine both, then delete the conflict markers.
3. **Add and commit:** Run `git add <file>` and `git commit` to complete the merge.

### Other Key GitHub Features
- **Repositories:** Store your project code, documentation, and full commit history online.
- **Pull Requests (PRs):** Propose, discuss, review, and merge changes cleanly between branches.
- **Issues:** Track bugs, enhancements, documentation tasks, and project ideas.
- **Forks:** Create a personal copy of someone else's repository under your own account to contribute safely.
- **GitHub Actions:** Automate testing, builds, and deployments whenever code is pushed.
- **GitHub Pages:** Host static websites directly from a GitHub repository.

### Key Takeaways from 17-12-2026
Today's hands-on practice gave me complete confidence in the end-to-end Git & GitHub workflow: configuring Git locally, initializing a repository, staging and committing snapshots, pushing to GitHub, isolating work on feature branches, collaborating through Pull Requests and Issues, and synchronizing merged changes back to my PC using `git pull`.
