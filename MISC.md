### Remove folder from git
The following steps will remove folder from git, but maintain the folder locally:
```
git rm -r --cached FolderName
git commit -m "Removed folder from repository"
git push origin master
```
Then inside .gitignore file:
```
/FolderName
```

More can be seen in this [post](https://stackoverflow.com/questions/6313126/how-to-remove-a-directory-from-git-repository)