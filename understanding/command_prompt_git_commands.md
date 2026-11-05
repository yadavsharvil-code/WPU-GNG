# 🖥️ Command Prompt & Git Commands

A quick reference guide to the commands used for navigating folders and working with GitHub repositories on Windows.

---

## 📁 Folder Navigation & Management

| Command | Use |
|---|---|
| `dir` | Displays all files and folders in the current directory. Helps check the contents of a folder. |
| `cd ..` | Moves from the current directory to its parent directory. |
| `cd LocalRepo` | Changes the current directory to the folder named `LocalRepo`. |
| `mkdir LocalRepo` | Creates a new directory named `LocalRepo` to organize files and projects. |
| `rd Test` | Deletes the empty folder named `Test`. |
| `rd /s Test` | Deletes `Test` and all its files and subfolders. |
| `rd /s /q Test` | Deletes the folder and its contents without asking for confirmation. |

> ⚠️ **Caution:** `rd /s` removes the folder’s contents. Use `/q` carefully because it suppresses confirmation.

---

## 🐙 GitHub CLI Commands

| Command | Use |
|---|---|
| `winget install --id GitHub.cli` | Installs GitHub CLI on a Windows computer, allowing GitHub commands to be used in the terminal. |
| `gh auth login` | Logs in to GitHub using GitHub CLI and enables terminal access to GitHub repositories. |
| `gh repo clone yadavsharvil-code/WPU-GNG` | Downloads the GitHub repository to the local computer, including its Git history. |

---

## 🌿 Git Commands

| Command | Use |
|---|---|
| `git init` | Initializes a new Git repository in the current directory by creating a `.git` folder. |
| `git status` | Shows the repository status, including modified, staged, and untracked files. |
| `git pull origin main` | Fetches changes from the remote repository `origin` and merges changes from its `main` branch into the current local branch. This helps keep the local code up to date. |

---

## 📝 Quick Notes

- **`origin`** usually refers to the remote repository connected to your local Git repository.
- **`main`** is the name of the branch from which changes are being pulled.
- **`git pull`** updates your local branch with changes from the remote branch.
- An empty folder is not tracked by Git on its own; Git tracks files, not empty directories.

---

## ❓ Questions to Ask While Practising

- Why was this command used?
- What did this command do?
