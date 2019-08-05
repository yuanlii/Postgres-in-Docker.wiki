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


### Pip freeze dependencies
pip freeze requirements.txt, also to reinstall all the dependencies using the following commands:
```
$ env1/bin/pip freeze > requirements.txt
$ env2/bin/pip install -r requirements.txt
```


### Postgres cheetsheet
- [most frequently-used Postgres commands](https://gist.github.com/Kartones/dd3ff5ec5ea238d4c546)