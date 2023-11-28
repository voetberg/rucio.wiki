## Before you push 
- Make sure you have a new branch using one of the below: 

```
./tools/create-patch-branch <unique issue number> '<short_change_message>'
./tools/create-feature-branch <unique issue number> '<short_change_message>'
```

- Run the pre-commit hook 

(Already installed, just run 'git commit -m' ) 

- Squash the commit history, checking your commit history

```
git log 
git reset --soft HEAD~N 
git commit -m "<feature/type>: <description> <Fix/Feature>: #<issue>"
git push <--force> 
```