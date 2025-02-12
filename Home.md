### 1. Clone the Repository  
```bash
git clone https://github.com/iliamunaev/Shell-Rebuild.git
cd Shell-Rebuild
```

### 2. Set Up Remote Repository (If Not Already Set)
```bash
git remote -v
```
If it's missing, add it manually:
```bash
git remote add origin https://github.com/iliamunaev/Shell-Rebuild.git
```
### 3. Create a New Branch
```bash
git checkout -b new-branch-name
```
### 4. Make Changes and Commit
```bash
git add .
git commit -m "Add: command parser functionality" # for instance
```
### 5. Push the Branch to GitHub
```bash
git push origin new-branch-name
```
### 6. Keep Your Local Branch Updated
```bash
git checkout main
git pull origin main
git checkout new-branch-name
git merge main
```

!!! INSTRACTIONS BELOW NOT TESTED YET
### 7. Create a Pull Request 

- Go to the GitHub repository: [Shell-Rebuild](https://github.com/iliamunaev/Shell-Rebuild)
- Click on "Compare & pull request" for the newly pushed branch.
- Add a title and a brief description of the changes.
- Click "Create pull request".
- Wait for a review and merge approval.

