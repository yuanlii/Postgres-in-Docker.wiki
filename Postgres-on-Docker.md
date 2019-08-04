Reference to [Setting up Docker & PostgreSQL — Connecting Locally — Using Advanced Functions](https://medium.com/@rrfd/setting-up-docker-postgresql-connecting-locally-using-advanced-functions-d8fe3bd58de6)

### Use Postgres on Docker

pull postgres image (version 9.6):
```
docker pull postgres:9.6
```

docker create container based on image:
```
docker create -v /var/lib/postgresql/data --name postgres9.6-database alpine
```
- --name the container. Can name it the version of postgres we’re using: postgres9.6-database
- alpine - a scaled down version of linux as an image in our container
  - Alpine is small, simple, and secure. Coming in at ~ 5 MB

run a specific process in the container:
```
docker run --name local-postgres9.6 -p 5432:5432 -e POSTGRES_PASSWORD=password -d --volumes-from postgres9.6-database postgres:9.6
```
- --name - naming the container local-postgres9.6
- -e - set the password to “password” 
- -p - set the port to 5432 so we can access it from Postico later
- --volumes-from tells the container to mount the /var/lib/postgresql/data volume from the postgres9.6-database container that we created in the previous step.
- Lastly, use postgres:9.6 to launch the container

Then get into postgres by using the following command:
```
>> Get into it
psql -h localhost -p 5432 -U postgres
```

result shows as below:
```
psql (11.4)
Type "help" for help.

postgres=# 
```
*potential risk: local postgres version different from docker postgres version --> is it gonna be a problem?

Understanding of the previous steps:
We have a alpine image of linux, which is linked to a container called postgres10.3-database with an attached volume. We’re then going to be running an instance of postgres 10.3 in that container which we called local-postgres10.3 which has an exposed port at 5432.


### Understanding between Container and Image
- container: Edits to a container are stored in a writeable layer. When the container is deleted, the writable layer is also deleted.
- Image: However edits, underlying image remains unchanged; If all containers have a unique writable layer, multiple containers can share access to the same image yet use their own data. 多个container可以对应同一个image





