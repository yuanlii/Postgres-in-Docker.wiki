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

### Configure DSN
General configuration steps can follow this [tutorial](https://www.cdata.com/kb/tech/postgresql-odbc-python-linux.rst).

First cd to home directory, and open in vscode, you can see all the hidden files in the editor. Create two files:
```
.odbc.ini file
```
and 
```
odbcinst.ini
```
The first file is used to define connection options, and the second one is used to define driver options. More can be seen in this [tutorial](https://db.rstudio.com/best-practices/drivers/). (Notice: to include the leading dot, which is used to hide the file)

Sample .obdc.ini file looks like below:
```
[ODBC Data Sources]
my_driver = postodbc

[ODBC]
Trace = 0

[my_driver]
Driver      = /usr/local/lib/psqlodbcw.so
ServerName  = localhost
Port        = 5432
Database    = postgres
Username    = XXX
Password    = XXX
```

Sample odbcinst.ini looks like below:
```
[ODBC Drivers]
postodbc = Installed

[postodbc]
Description     = PostgreSQL ODBC driver
Driver          = /usr/local/lib/psqlodbcw.so
Setup           = /usr/local/lib/psqlodbcw.so
Debug           = 0
```

Usually, the system will try to find these two files in the certain orders. More can be seen in this [tutorial](https://www.simba.com/products/PostgreSQL/doc/ODBC_InstallGuide/mac/content/odbc/re/configuring/odbcini.htm).

### Create database and tables

drop database if exists:
```
DROP DATABASE [ IF EXISTS ] name
```
create database, for example:
```
CREATE DATABASE lusiadas;
```

navigate to database:
```
postgres=# \c banking
```
list all tables in database:
```
banking=# \dt
```
More commands can be seen in this [tutorial](https://chartio.com/resources/tutorials/how-to-list-databases-and-tables-in-postgresql-using-psql/)

### Create tables using Python
sample python file for connecting postgresSQL and create new tables:
```python
conn = pyodbc.connect(dsn="my_driver")
crsr = conn.cursor()
# crsr = conn.execute("SELECT 123 AS n")


# Open and read the file as a single buffer
script_path = '/Users/liyuan/Desktop/Docker-hw/create_banking_db.sql'
fd = open(script_path, 'r')
sql_script = fd.read()
fd.close()

# Get all SQL statements (split on ';')
sql_statements = sql_script.split(';')

# Execute SQL statements
for statement in sql_statements:
    if not statement.strip():
        continue
    crsr.execute(statement)
    print('Statement executed:'+ ' %s' % str(statement) + '\n')

conn.commit()
crsr.close()
conn.close()
```

Remember to define a cursor using:
```python
crsr = conn.cursor()
```
and use cursor to execute each statement using:
```python
crsr.execute(statement)
```
and important step is to commit your changes using: (*otherwise, it won't make any actual changed to the database)
```python
conn.commit()
```
then finally to close the cursor and connection:
```
conn.commit()
crsr.close()
conn.close()
```
More details can be seen in this [post](https://stackoverflow.com/questions/7744742/cant-create-tables-in-access-with-pyodbc)

### Populate csv data to Postgres

Import CSV file into a table using COPY statement:
```
COPY persons(first_name,last_name,dob,email) 
FROM 'C:\tmp\persons.csv' DELIMITER ',' CSV HEADER;
```
* more can be seen in this [tutorial](http://www.postgresqltutorial.com/import-csv-file-into-posgresql-table/)
* [tutorial](https://www.postgresql.org/docs/9.2/populate.html) of how to populate database of Postgres

Drop table if exists:
```
DROP TABLE [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```
reference:
* reference from [official documentation](https://www.postgresql.org/docs/8.2/sql-droptable.html)
* [Tutorial: Loading Data into Postgres using Python and CSVs](https://www.dataquest.io/blog/loading-data-into-postgres/)


### SQL queries
[tutorial](http://www.sqlservertutorial.net/sql-server-basics/sql-server-cross-join/) of cross join

*Others:
- [SI664 Heritage Site folder](https://github.com/yuanlii/SI664_Heritagesites/tree/master/scripts/venv)
- [use github with secret keys](https://stackoverflow.com/questions/29056008/using-github-with-secret-keys)
- [SI664 populate data into MySQL database](https://github.com/yuanlii/SI664-scripts/blob/master/scripts/input/sql/unesco_heritage_sites.sql)