Reference to [Setting up Docker & PostgreSQL — Connecting Locally — Using Advanced Functions](https://medium.com/@rrfd/setting-up-docker-postgresql-connecting-locally-using-advanced-functions-d8fe3bd58de6)

Can download image directly from [Docker hub](https://hub.docker.com/search?q=postgres&type=image)

### Use Postgres on Docker

1.pull postgres image (version 9.6):
```
$ docker pull postgres:9.6
```

2.docker create container based on image:

TODO: might need further modification -> use docker build directly with the following command:
```
$ docker build - < Dockerfile
```
Step by step:
First need to prepare a Dockerfile, for example:
```
# Dockerfile
FROM postgres:9.4

RUN mkdir -p /tmp/psql_data/

COPY db/structure.sql /tmp/psql_data/
COPY scripts/init_docker_postgres.sh /docker-entrypoint-initdb.d/
```
- db/structure.sql is a sql dump, useful to initialize the first tablespace.

Then create the .sh file, an example is as below: (reference from this stack overflow [post](https://stackoverflow.com/questions/29600369/starting-and-populating-a-postgres-container-in-docker))
```
DATABASE_NAME="db_name"
DB_DUMP_LOCATION="/tmp/psql_data/structure.sql"

echo "*** CREATING DATABASE ***"

# create default database
gosu postgres postgres --single <<EOSQL
  CREATE DATABASE "$DATABASE_NAME";
  GRANT ALL PRIVILEGES ON DATABASE "$DATABASE_NAME" TO postgres;
EOSQL

# clean sql_dump - because I want to have a one-line command

# remove indentation
sed "s/^[ \t]*//" -i "$DB_DUMP_LOCATION"

# remove comments
sed '/^--/ d' -i "$DB_DUMP_LOCATION"

# remove new lines
sed ':a;N;$!ba;s/\n/ /g' -i "$DB_DUMP_LOCATION"

# remove other spaces
sed 's/  */ /g' -i "$DB_DUMP_LOCATION"

# remove firsts line spaces
sed 's/^ *//' -i "$DB_DUMP_LOCATION"

# append new line at the end (suggested by @Nicola Ferraro)
sed -e '$a\' -i "$DB_DUMP_LOCATION"

# import sql_dump
gosu postgres postgres --single "$DATABASE_NAME" < "$DB_DUMP_LOCATION";


echo "*** DATABASE CREATED! ***"
```

Finally, we are able to run:
```
(venv) Yuanlii:Docker-hw liyuan$ docker build -t yuanlii/custom_psql .
```
```
(venv) Yuanlii:Docker-hw liyuan$ docker run -d --name custom_psql_running -p 5432:5432 yuanlii/custom_psql
```
Above command will build a container, but exist immediately; instead try implement the command below to keep the container running in the background: (updated: still not work)
```
$ docker run -t -d --name custom_psql_running -p 5432:5432 custom_psql
```

How to keep container running in the background, by adding -f dev/null :
```
$ docker run -d centos tail -f /dev/null
```
(*centos is the name of the image)

__Notice__:
Below is creating a container based on the source image:
```
$ docker create -v /var/lib/postgresql/data --name postgres9.6-database alpine
```
- --name the container. Can name it the version of postgres we’re using: postgres9.6-database
- alpine - a scaled down version of linux as an image in our container
  - Alpine is small, simple, and secure. Coming in at ~ 5 MB

3.run a specific process in the container:
```
$ docker run --name local-postgres9.6 -p 5432:5432 -e POSTGRES_PASSWORD=password -d --volumes-from postgres9.6-database postgres:9.6
```
- --name - naming the container local-postgres9.6
- -e - set the password to “password” 
- -p - set the port to 5432 so we can access it from Postico later
- --volumes-from tells the container to mount the /var/lib/postgresql/data volume from the postgres9.6-database container that we created in the previous step.
- Lastly, use postgres:9.6 to launch the container

Then get into postgres by using the following command:
```
>> Get into it
$ psql -h localhost -p 5432 -U postgres
```

result shows as below:
```
psql (11.4)
Type "help" for help.

postgres=# 
```
*potential risk: local postgres version different from docker postgres version --> is it gonna be a problem?
目前使用中还没出现什么问题

__Understanding of the previous steps__:
We have a alpine image of linux, which is linked to a container called postgres10.3-database with an attached volume. We’re then going to be running an instance of postgres 10.3 in that container which we called local-postgres10.3 which has an exposed port at 5432.


4. Check if container is working okay:
```
$ docker container ls
```
Check all the images you have downloaded:
```
$ docker image ls
```
*Notice: Postgres and alpine are images, but are being run differently. One in the container and one below the container

5. 正常usage of postgres
Use command below to list all the users of postgres --> *notice: the result will show all postgres users that have registered __locally__
```
postgres=# \du
```
Show all the databases that are currently in use:
```
postgres=# \dl+
```
6. More checking of docker posgres
Shut everything down, and log back in to make sure everything is saved correctly
```
$ docker stop local-postgres9.6
```
and 
```
$ docker rm -v local-postgres10.3
```
Then restart again:
```
$ docker run --name local-postgres9.6 -p 5432:5432 -e POSTGRES_PASSWORD=password -d --volumes-from postgres9.6-database postgres:9.6
```
*notice: remember to shut down your local postgres server first before you run the Postgres in docker; Can use 
```
$ pg_ctl -D /usr/local/var/postgres stop
```
to shut down the local Postgres server.

Then you will be able to run and invoke the postgres in docker:
```
$ psql -h localhost -p 5432 -U postgres
```
Again checking postgres, using several commands such as the following:
```
postgres=# \du+
```

## Initialize postgres in Docker 
1. Dockerfile - used to define docker image, and load database schema
```
# specify postgres image & version
FROM postgres:9.6
ENV POSTGRES_PASSWORD 12345
# Below used to add init.sql to docker for it to run
ADD init.sql /docker-entrypoint-initdb.d/init.sql
```

2. setup.sh - used to build & run docker image
```
# build a docker image named as yuanlii/custom_psql, and don't forget the period in the end (specifying the current directory)
docker build -t yuanlii/custom_psql .

# create a docker network
docker network create -d bridge my-bridge-network

# run docker image to create a container
docker run -t --rm -d -p 5432:5432 --network my-bridge-network --name custom_psql_running yuanlii/custom_psql
```
- -t - tag
- --rm - remove the container while it finishes
- -p - port, usually specify as 5432:5432
- network - need to create a network first, named it `my-bridge-network`
- name - the name for the docker container, named as `custom_psql_running`
- at last, specify the image currently using to create the container, e.g., `yuanlii/custom_psql`

*Notice: For best practice, can also separate `docker build` and `docker run` function:
e.g., docker-build.sh:
```
docker build -t yuanlii/custom_psql .
```
docker-run.sh:
```
# we created a network first: `docker network create -d bridge my-bridge-network`
docker run -t --rm -d -p 5432:5432 --network my-bridge-network --name custom_psql_running yuanlii/custom_psql
```
- -d - 注意使用detached mode，otherwise可能报错

MISC:
Use the following command will run the .sh file (shell script file) directly 
```
$. .\docker-build.sh 
```
can also use `&&` to run two .sh files at the same time:
```
$. .\docker-build.sh && .\docker-run.sh
```

After creating the container, can right click on container in VScode directly to enter the shell of the VM. When inside the VM, command scripts are written in the same way as locally. 

Get inside postgres:
```
psql -h localhost -p 5432 -U postgres
```
will get output of 
```
psql (9.6.14)
Type "help" for help.

postgres=# 
```
then you may inspect the database as you want, more postgres commands can be accessed [here](https://github.com/yuanlii/Postgre-project/wiki/PostgreSQL-Setup)

*Helpful command:
Check running processes:  (reference from [post](https://stackoverflow.com/questions/7975414/how-to-check-status-of-postgresql-server-mac-os-x))
```
ps auxwww | grep postgres
```
So you can use the above command to check whether the db is connected successfully or not.


### Debug小结
- something fails --> try simply your codes + run it line by line to see what went wrong
- meanwhile, reference official documentation to make it as close as possible
- 在查stack overflow时候，遇到不清楚的概念，可以先去official documentation理解一下 --> 尽量理解整个process的workflow & structure

### Further study: 
Understanding between Container and Image:
- container: Edits to a container are stored in a writeable layer. When the container is deleted, the writable layer is also deleted.
- Image: However edits, underlying image remains unchanged; If all containers have a unique writable layer, multiple containers can share access to the same image yet use their own data. 多个container可以对应同一个image

注意：每次修改Dockerfile，都需要重新docker build这个image (container会随着image被remove而被remove，因此可以不用管它）

postgres在用default user postgres的时候，可以不需要用password就可以进入shell.

### MISC
- [Container Network Creation](https://severalnines.com/blog/deploying-postgresql-docker-container)
- [Using Docker compose](https://www.saltycrane.com/blog/2019/01/how-run-postgresql-docker-mac-local-development/)


#### More reference
- [Setting up Docker & PostgreSQL — Connecting Locally — Using Advanced Functions
](https://medium.com/@rrfd/setting-up-docker-postgresql-connecting-locally-using-advanced-functions-d8fe3bd58de6)
- [Starting and populating a Postgres container in Docker](https://stackoverflow.com/questions/29600369/starting-and-populating-a-postgres-container-in-docker#comment76077388_36532635)
- [A beginner's guide to setting up your own Postgres database server with Docker and Flask!](https://mukulrathi.com/docker-postgres-flask/)


## update: Docker Postgres cheatsheet (08/25/20)
1) preparation:
- Dockerfile:
```
FROM postgres:12  // the version of postgres you are looking for

ENV POSTGRES_PASSWORD 12345   // postgres password
ENV POSTGRES_USER yuanli      // username, db needs to be consistent with you Django app
ENV POSTGRES_DB portfolio_db
ENV PGDATA /var/lib/postgresql/data // location to store all postgres data (can create a separate folder)
```
- build.sh
```
docker build \
    -f Dockerfile \
    -t my-postgres:0.0.1 .   // name your postgres

```
- run.sh
```
docker run -d \
    --name my-postgres-instance \
    -v ${PWD}/data:/var/lib/postgresql/data \   // volume mount to this dir
    -p 5432:5432 \   // important: consistent with default postgres so as to use in web app
    my-postgres:0.0.1
```
`. ./run.sh` and `. ./build.sh` to build Docker environment

2) run Docker build & run
  - after docker is set up, enter the docker environment such as:
    `docker exec -it 34f17c3cb30bb831aa900ec29084edd2dd18f883c6dcd610c2799cadc3f9b217 /bin/sh -c "[ -e /bin/bash ] && /bin/bash || /bin/sh"`
     - if using VS code, can use extension to achieve such 

3) postgres commands
   use`# psql -U yuanli portfolio_db` to enter DB from Docker shell
   - `postgres=# \l` - list db

4) open web app
   - if using Django, `python manage.py runserver`
   - recap about Django:
     - cautious when model changes => `python manage.py makemigrations` each time after model changes, and `python manage.py migrate` to migrate data to postgres DB
        - Issue: Django migrate value invalid?
          Solution: delete the previous migration files e.g.,`{repo}/migrations/0007_auto_20200826_0440.py` then run `python manage.py makemigrations` and `python manage.py migrate` again
