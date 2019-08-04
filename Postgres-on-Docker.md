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

run a specific process in the container.
```
docker run --name local-postgres9.6 -p 5432:5432 -e POSTGRES_PASSWORD=password -d --volumes-from postgres9.6-database postgres:9.6
```
- --name - naming the container local-postgres9.6
- -e - set the password to “password” 
- -p - set the port to 5432 so we can access it from Postico later
- --volumes-from tells the container to mount the /var/lib/postgresql/data volume from the postgres9.6-database container that we created in the previous step.
- Lastly, use postgres:9.6 to launch the container





