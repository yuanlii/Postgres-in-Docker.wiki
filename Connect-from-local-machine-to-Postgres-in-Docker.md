### Edit postgres in Docker
Enter a docker container by using the following: 
```
$ docker exec -it my-postgres bash
```
- my-postgres - a container previously built after docker run

Get inside the postgres shell by using 
```
# psql -h localhost -U postgres -d postgres
```
Then open pgAdmin, you will be able to see the database that you created in the docker postgres.

Can further check in postgres shell, for example:
```
postgres=# select * from account;
 account_id | balance | created_on
------------+---------+------------
(0 rows)
```
Can specify the following line in your .sql file, in order to specifically connect to the database that you want: (after the database is created)
```
\connect banking_db;
```

__Create schema vs. create database__:
By default, postgres will create tables in the database with schema "public"; So you can specify your own schema within the database, or can also leave as default schema.