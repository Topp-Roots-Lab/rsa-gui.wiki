```
DB Server: mercury.bioinformatics.danforthcenter.org
DB Server Product: MariaDB (MySQL-compatible)
DB Name: rsa_gia
DB Storage Engine: InnoDB
Backup Information:
  Type: logical, full, online backup
  Task: cron job of rsa-data user on pluto.bioinformatics.danforthcenter.org
  Frequency: Every day at 2 am
  DB credentials: ~rsa-data/.my.cnf
  Directory: /shared/backups/db_backups/
  Retention: 90 days
  Error Reporting: bioinfo-alerts@danforthcenter.org
```
The admin should make sure that the DB server and the backup task are always running, that they have enough disk space, etc.
