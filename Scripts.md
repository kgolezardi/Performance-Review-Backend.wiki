# Backup
## Dump
```
docker-compose exec database pg_dumpall -c -U postgres > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql
```

## Restore
```
cat dump_<date>.sql | docker exec -i <database-docker-name> psql -U <postgres-user>
```