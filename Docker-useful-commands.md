List docker processes
```
$ docker ps
```

Execute script in a container
```
$ docker exec -it <CONTAINER ID|CONTAINER NAME> bash
```

Verify available databases
```
# mysql -u root -p laravel_boilerplate
mysql> show databases;
```

Remove all docker-compose images
```
$ docker-compose rm -v
```
