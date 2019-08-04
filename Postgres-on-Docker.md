### Use Postgres on Docker

pull postgres image (version 9.6):
```
docker pull postgres:9.6
```

docker create container based on image:
```
docker create -v /var/lib/postgresql/data --name postgres9.6-database alpine
```





