---
title: Split a Folder into a Repository
---
## Steps
1. Make a fresh clone, because `git-filter-repo` rewrites the history and removes the remote `origin`:
   ```bash
   git clone <url> new-repository
   cd new-repository
   ```
2. Install [`git-filter-repo`](https://github.com/newren/git-filter-repo):
   ```bash
   sudo pacman -S git-filter-repo
   ```
3. Run one of these two commands.
   - Keep the folder at its path and remove all other files:
     ```bash
     git-filter-repo --path DIRECTORY-NAME/
     ```
   - Make the folder the root of the repository:
     ```bash
     git-filter-repo --subdirectory-filter DIRECTORY-NAME
     ```
4. Add the new remote:
   ```bash
   git remote add origin <new-url>
   ```
5. Push to the new repository:
   ```bash
   git push -u origin BRANCH-NAME
   ```
