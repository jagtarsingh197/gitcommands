```bash
sudo apt update
sudo apt install git gh
git --version
gh --version
```

- `git --version` prints the installed Git version.
- `gh --version` prints the installed GitHub CLI (`gh`) version.

Set the name and email Git uses to identify your commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

```bash
git config --list
```

- `git config --list` displays the Git configuration settings currently in effect.

Clone the GitHub repository and check its current state:

```bash
git clone https://github.com/jagtarsingh197/gitcommands.git
```

- `git clone` downloads a copy of the repository to your computer.

Enter the cloned folder, then check its current state:

```bash
cd gitcommands
git status
```

- `git status` shows the current branch and whether there are uncommitted changes.

## Git's four areas

Git organizes changes across four areas:

1. **Working directory** - the local files you view and edit.
2. **Staging area** - the changes selected to be included in the next commit.
3. **Local repository** - committed changes stored in your local Git repository.
4. **Remote repository** - the shared repository hosted on GitHub or another Git server.

```text
Working directory --> Staging area --> Local repository --> Remote repository
        ^                                                    |
        +------------------------ git pull ---------------------+
```

### Working directory

Edit project files in the working directory. Use `git status` to see modified or untracked files.

```bash
git status
```

### Staging area

Add changes from the working directory to the staging area:

```bash
git add <file>
git add .
git status
```

Use `git restore --staged <file>` to remove a file from the staging area while keeping its working-directory changes.

### Local repository

Create a commit from the staged changes and store it in the local repository:

```bash
git commit -m "Describe the changes"
git log --oneline
```

### Remote repository

Send local commits to the remote repository:

```bash
git push
```

Download changes from the remote repository and update the local branch:

```bash
git pull
```

Download new remote branch and commit information without changing the working directory or local branch:

```bash
git fetch
```

### `git fetch` vs `git pull`

| Command | What it does | Updates working directory |
|---|---|---|
| `git fetch` | Downloads remote changes and updates remote-tracking references | No |
| `git pull` | Downloads remote changes and merges or rebases them into the current local branch | Yes |

Merge the `additional-commands` branch into the current branch:

```bash
git merge additional-commands
```

The following demos use separate local repositories, so they do not affect your project. Run each demo from the same parent directory; open a new terminal or run `cd ..` before starting the second demo.

### Merge demo: resolve a conflict

This self-contained demo creates a local `main` and `child` branch. Both change the same line, so merging `main` into `child` intentionally causes a conflict. Run these commands from the folder where you want the demo directory created:

```bash
mkdir git-merge-demo
cd git-merge-demo
git init -b main
git config user.name "Git Learning"
git config user.email "git-learning@example.com"

printf 'Original line\n' > demo.txt
git add demo.txt
git commit -m "Add original line"

git switch -c child
printf 'Change from child\n' > demo.txt
git commit -am "Change line on child"

git switch main
printf 'Change from main\n' > demo.txt
git commit -am "Change line on main"

git switch child
git merge main
```

The merge is expected to stop with a conflict in `demo.txt`. Resolve it by keeping both changes, then complete the merge commit:

```bash
printf 'Change from main and child\n' > demo.txt
git add demo.txt
git commit -m "Merge main into child"
git log --oneline --graph --all
```

### Rebase demo: resolve a conflict

This separate demo creates the same branch history, then rebases `child` onto `main`. The same-line edits intentionally cause a conflict during the rebase:

```bash
mkdir git-rebase-demo
cd git-rebase-demo
git init -b main
git config user.name "Git Learning"
git config user.email "git-learning@example.com"

printf 'Original line\n' > demo.txt
git add demo.txt
git commit -m "Add original line"

git switch -c child
printf 'Change from child\n' > demo.txt
git commit -am "Change line on child"

git switch main
printf 'Change from main\n' > demo.txt
git commit -am "Change line on main"

git switch child
git rebase main
```

The rebase is expected to stop with a conflict in `demo.txt`. Resolve it by keeping both changes, stage the resolved file, and continue replaying the child commit:

```bash
printf 'Change from main and child\n' > demo.txt
git add demo.txt
git rebase --continue
git log --oneline --graph --all
```

During a rebase, use `git rebase --continue` after resolving and staging each conflict; do not run `git commit`. The rebase replays the child commits on top of `main`, rewriting their commit IDs. The merge demo instead creates a merge commit and leaves the original child commit intact. Both demos are local and do not change your actual project branches or require a remote.

Create and switch to a new branch in one step:

```bash
git switch -c newbranch
```

To create and publish the `additional-commands` branch:

```bash
git branch additional-commands
git switch additional-commands

git push --set-upstream origin additional-commands
```

## `git checkout`

`git checkout` is an older command that can switch branches, create branches, or restore files. Modern Git provides clearer commands for these tasks:

| Older command | Modern equivalent | What it does |
|---|---|---|
| `git checkout test1` | `git switch test1` | Switches to the existing `test1` branch |
| `git checkout -b test1` | `git switch -c test1` | Creates and switches to `test1` |
| `git checkout -- demo.txt` | `git restore demo.txt` | Restores `demo.txt` from the staging area |

Restoring a file this way discards its unstaged changes. Use `git switch` for branch changes and `git restore` for restoring files.

