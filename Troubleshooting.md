
---
### Troubleshooting

#### #1
```
"ERROR: for nginx  Cannot start service nginx: OCI runtime create failed: container_linux.go:345:" ...
```

https://github.com/docker/compose/issues/4039#issuecomment-276037199

Change database name, you must rebuild in this way. the following command to recreate anonymous volumes:
```
docker-compose up -d --build --force-recreate --renew-anon-volumes db
```

modify php.ini
```
docker exec -it php vi /usr/local/etc/php/php.ini-development
```

#### #2
```
MYSQL CONTAINER: /run/mysqld/mysqld.sock (esto puede ser el sock)
```
https://stackoverflow.com/questions/4219970/warning-mysql-connect-2002-no-such-file-or-directory-trying-to-connect-vi