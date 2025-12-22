## **Exporting database**

To perform export of crew_pgdata volume (database) use next command:
```
docker run --rm \
  -v crew_pgdata:/data \
  -v /my/path:/backup \
  alpine sh -c "cd /data && tar cf /backup/backup.tar ."
```
Where:
* /my/path - absolute path to directory where backup will be stored
* crew_pgdata - name of database volume
* backup.tar - name of exported archive
As a result you will get .tar.gz archive with your backup.

---

## **Importing database**
To perform import of database volume use next command:
```
docker run --rm \
  -v crew_pgdata:/data \
  -v /my/path/backup.tar:/backup.tar:ro \
  --name db_import \
  alpine sh -c "cd /data && tar xf /backup.tar"
```
Where:
* /my/path - absolute path to directory where backup will be stored
* crew_pgdata - name of database volume
* backup.tar - name of archive with exported database