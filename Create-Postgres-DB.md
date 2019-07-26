reference:
- [python connect to postgreSQL](https://github.com/JeffAMcGee/www/blob/master/content/postgresql-pyodbc-mac.md)
- [question on set up postgreSQL driver](https://stackoverflow.com/questions/34407531/connect-pyodbc-to-postgres)
- [More question on set up postgreSQL driver](https://stackoverflow.com/questions/44337348/pyodbc-connection-issue-with-psqlodbc-driver-on-osx)
- [Connect to PostgreSQL Data in Python on Linux/UNIX](https://www.cdata.com/kb/tech/postgresql-odbc-python-linux.rst)

### install psqlodbc 
Can download postgreSQL psqlodbc file on official website - [link](https://www.postgresql.org/ftp/odbc/versions/);
You may also brew install it directly.


### Design database schema
Online tool for drawing diagram - [dbdiagram.io](https://dbdiagram.io/d)
Other tools to consider:
- [quickDBD](https://app.quickdatabasediagrams.com/#/)

postgres SQL create tables - [documentation](http://www.postgresqltutorial.com/postgresql-create-table/)

### MISC
create requirements.txt:
```
pip freeze > requirements.txt
```
and add to github repo:
```
git add requirements.txt
```
create gitignore file and exclude files not want to upload to github repo, e.g., venv, .DS_store, etc.
To stop tracking a file that is currently tracked, use: 
```
git rm --cached
```
The rm -r command will recursively remove your folder: (warning! will delete folder from local folder as well!)
```
git rm -r folder-name
```


*Others:
- [SI664 Heritage Site folder](https://github.com/yuanlii/SI664_Heritagesites/tree/master/scripts/venv)