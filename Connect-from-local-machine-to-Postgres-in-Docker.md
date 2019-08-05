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