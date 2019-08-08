## Configure ODBC

reference: [Configuring ODBC on Mac OS X](https://drill.apache.org/docs/configuring-odbc-on-mac-os-x/)
When using Mac OS X, the installer will creates a sample user DSN in odbc.ini in either of the following locations:
```
~/Library/ODBC/odbc.ini
~/.odbc.ini
```

You may configure your `.odbc.ini` file by using the following:
```
[ODBC Data Sources]
my_driver = postodbc

[ODBC]
Trace = 0

[my_driver]
Driver      = /usr/local/lib/psqlodbcw.so
ServerName  = localhost
Port        = 5432
Database    = banking_db
Username    = postgres
Password    = 12345
```

And configure your `odbcinst.ini` file by using the following:
```
[ODBC Drivers]
postodbc = Installed

[postodbc]
Description     = PostgreSQL ODBC driver
Driver          = /usr/local/lib/psqlodbcw.so
Setup           = /usr/local/lib/psqlodbcw.so
Debug           = 0
```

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

### Populate data into many-to-many relation table

By using cursor.execute("insert into ... values (?..) returning customer_id) to get back the auto-incremented customer_id, and insert into the many-to-many relation table:
```
# populate customer data
    crsr.execute("INSERT INTO customer (first_name, last_name, street_address, city, state_, zip, created_on) VALUES (?,?,?,?,?,?,?) RETURNING customer_id", (first_name, last_name, address, city, state, zip_code, date))
    # get customer_id returned
    customer_id = crsr.fetchone()[0]
```

### Postgres Foreign Keys

[Usage of Foreign keys in Postgres](https://www.postgresql.org/docs/8.1/tutorial-fk.html) --> good
```
CREATE TABLE cities (
        city     varchar(80) primary key,
        location point
);

CREATE TABLE weather (
        city      varchar(80) references cities(city),
        temp_lo   int,
        temp_hi   int,
        prcp      real,
        date      date
);
```
Now insert below will raise error:
```
INSERT INTO weather VALUES ('Berkeley', 45, 53, 0.0, '1994-11-28');
```
```
ERROR:  insert or update on table "weather" violates foreign key constraint "weather_city_fkey"
DETAIL:  Key (city)=(Berkeley) is not present in table "cities".
```

