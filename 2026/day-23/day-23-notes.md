# Day 23 – Git Branching & Working with GitHub

## Task

Now that you know how to create repos, stage, and commit — it's time to learn the most powerful concept in Git: **branching**. Branches let you work on features, fixes, and experiments in isolation without breaking your main code. You'll also push your work to GitHub for the first time.




### Task 1: Understanding Branches
Answer these in your `day-23-notes.md`:
1. What is a branch in Git?
   A branch is a lightweight, movable pointer to a specific commit in your repository's history.
   
 Why do we use branches instead of committing everything to `main`?

 Keep main stable and deployable: main typically holds working, tested code. Developing in a separate branch keeps broken or half-finished work out of main.

Isolate features and experiments: You can build a feature or test an idea on a branch, and discard the branch cleanly if it does not work out.

Collaborate with less conflict: Multiple people can work on different tasks at the same time in separate branches and review changes (via pull requests) before merging.

Handle urgent fixes cleanly: If production needs a quick bug fix while you are mid-feature, you can branch off main, patch the bug, and merge it without dragging unfinished feature code along.
 What is `HEAD` in Git?
 
  it will show latest commit in the files
  
6. What happens to your files when you switch branches?

When you switch branches (using git switch <branch> or git checkout <branch>), Git updates your working directory

---

### Task 2: Branching Commands — Hands-On
In your `devops-git-practice` repo, perform the following:
1. List all branches in your repo
 git branch -a

Create a new branch called `feature-1`
git branch feature-1

 Switch to `feature-1`

 git switch feature-1

 
  Create a new branch and switch to it in a single command — call it `feature-2`

  git switch -c feature-2

 Try using `git switch` to move between branches — how is it different from `git checkout`?

 git switch feature-1

 Make a commit on `feature-1` that does **not** exist on `main`

 echo "Feature 1 work" > feature1.txt
git add feature1.txt
git commit -m "Add feature1.txt on feature-1"


 Switch back to `main` — verify that the commit from `feature-1` is not there

 git switch main
git log --oneline -n 5


9. Delete a branch you no longer need

   git branch -d feature-2


---

### Task 3: Push to GitHub
1. Create a **new repository** on GitHub (do NOT initialize it with a README)

login into git hub create new repo  first-repo 
<img width="1010" height="264" alt="image" src="https://github.com/user-attachments/assets/2ad842a9-55d7-468e-8a3e-72085b6a6f1f" />

 Connect your local `devops-git-practice` repo to the GitHub remote

 git clone https://github.com/mitali2301/first-repo.git

4. Push your `main` branch to GitHub
  vim file.txt
git add file.txt
git commit -m "all file"
git main
git remote -v
add ssh key to github local
git push origin main


6. Push `feature-1` branch to GitHub

 git push origin feature-1

8. Verify both branches are visible on GitHub
Reload your devops-git-practice repository page on GitHub.

Open the branch dropdown (usually showing main at the top left of the file lis


7. Answer in your notes: What is the difference between `origin` and `upstream`?

origin and upstream are conventional remote names (aliases for repository URLs), not built-in Git keywords:

origin: The default name Git gives to the remote repository you cloned from or first pushed to—typically your own repository (or your fork on GitHub).

upstream: A convention used when you fork someone else's repository to refer to the original source repository you forked from, so you can pull new changes from it into your fork.

---

### Task 4: Pull from GitHub
1. Make a change to a file **directly on GitHub** (use the GitHub editor)
create new file mitali.txt

3. Pull that change to your local repo
  get pull main origin

5. Answer in your notes: What is the difference between `git fetch` and `git pull`?

Use git fetch when you want to see what teammates pushed first, review diffs, or avoid unexpected merge conflicts while working on local changes.

Use git pull when you are on a branch (like main) and want to bring down and apply the latest remote commits in a single command.
---

### Task 5: Clone vs Fork
 **Clone** any public repository from GitHub to your local machine

 git clone https://github.com/mitali2301/first-repo.git
 
 **Fork** the same repository on GitHub, then clone your fork
 mkdir -p ~/forks && cd ~/forks
git clone https://github.com/mitali2301/Spoon-Knife.git
cd Spoon-Knife
git remote -v




