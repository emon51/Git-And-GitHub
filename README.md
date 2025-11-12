# Git:
Git is a version control system that helps us track changes in our code and collaborate with others by keeping a history of all edits made to a project.

# To check Git version in our machine:
Open CMD (Windos + S) and type 
```
git -v
```

# To get Git Configed Informations from CMD:
```
git config --get user.name
git config --get user.email
```

# To show Git status: 
```
git status
```

# Create a new folder or directory:
```
mkdir [directoryName]
```
- Example: mkdir myFolder

# Change directory: 
```
cd [directoryName]
```

# Create a new file to a directory:
```
touch [fileName]
```
- Example: touch hello.py or touch test.txt

# To view or edit file's content: 
```vim [fileName]``` or ```vi [fileName]``` 
- Enter ```i``` to on insert mode.
- Enter ```esc``` to off insert mode.
- Enter ```:q``` to quit if we don't make any changes [before quit must be off insert mode].
- Enter ```:wq``` to save changes and quit.

# To stage files: 
```
git add [fileName1], [fileName2], ...
```
# To stage all files at once:
```
git add .
```
# To commit changes: 
```
git commit -m '[commitMessage]'
```
- Example: git commit -m 'Added a line'

# To get git log: 
``` git log``` or ```git log --oneline``` (minimal view or compact view) 

# To view all git activity:
```
git reflog
```
# To reset a specific commit: 
```
git reset --hard [hashed_id_of_commit]
```

# To unstage or untrack file:
```
git rm --cached [fileName]
```
# To delete file permanently:
```
git rm [fileName]
```

# To keep one or multiple files in untracking state always: 
1. Create a file named .gitignore file ```git touch .gitignore```
2. Write file name/s inside .gitignore file ```vi .gitignore```

# To show all branches: 
```git branch --list``` or ```git branch -a``` 

# To create a new branch: 
```
git branch [branchName]
```

# To switch new branch: 
```
git branch switch  [branchName]
```

# To merge branch1 and branch2: 
First, switch to the branch you want to merge into.
   ```
   git merge [branch2Name]
   ```

# To rename branch:
```
git branch -m [newName]
```

# To delete branch: 
```
git branch -d [branchName]
```

# To delete branch permanently: 
```
git branch -D [branchName]
```
**Git Stash: Temporarily saves uncommitted changes so we can switch branches safely or making git stash we can move to another branch without commiting anything.**
# To make stash: 
```git stash``` or ```git stash -a```

# To show stash list:
```
git stash list
```

# To show stash code: 
```
git stash show -p
```

# To return back the stash code to a file:
```
git stash pop
```









