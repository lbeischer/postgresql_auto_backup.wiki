Welcome to the postgresql_auto_backup wiki!


Note that this script assumes the following backup steps have been taken:

In postgres.conf the following changes have been made:
* wal_level = hot_standby 
* max_wal_senders = 5 
* wal_keep_segments = 20 
* archive_mode = on 
* archive_command = ' copy "%p" "C:\pgbackup\wal_logs\%f" '

In POSTGRESQL a user has been made with replication permissions using: 
* CREATE USER backupscripts REPLICATION LOGIN ENCRYPTED PASSWORD 'postgres';

In pg_hab.conf: 
* A replication connection has been allowed to the list of allowed connections. i.e. add the line: host replication backupscripts ::1/128 md5

I hope this is useful to those trying to do this from scratch. Took several days to combine all sources to get this right and automated