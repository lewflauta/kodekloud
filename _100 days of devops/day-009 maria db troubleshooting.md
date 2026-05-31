

---

# KodeKloud 100 Days of DevOps - Day 9: MariaDB Troubleshooting

## OBJECTIVES

Troubleshoot and resolve a critical issue where the MariaDB service is down on the Stratos DC database server. Restore the service so the Nautilus application can successfully connect to the database.

## PREREQS

* SSH access to the database server (typically `stdb01` in Nautilus architecture).
* `sudo` or `root` privileges to manage system services and change file ownership.

## TECH

* Linux (CentOS/RHEL)
* MariaDB
* systemd (`systemctl`, `journalctl`)

## STEPS TAKEN

1. **Connect to the Database Server**: SSH into the specific database node (e.g., `stdb01`) where the MariaDB service is hosted.
2. **Investigate the Service Status**: Run a status check on the MariaDB service to confirm it is down and look for immediate error codes.
3. **Analyze the Logs**: Use `journalctl` to investigate the system logs for the `mariadb` unit to pinpoint exactly why the service failed to start.
4. **Fix the Root Cause**: In this specific scenario, the issue is almost always caused by incorrect file ownership on the database data directory. The `/var/lib/mysql` directory must be owned by the `mysql` user, but it often gets changed to `root` or another user by mistake. Correct the ownership recursively.
5. **Start and Enable**: Once the permissions are fixed, start the service and enable it so it persists across reboots.

## VERIFICATION STEPS

1. Run `systemctl status mariadb` and ensure the output says **Active: active (running)**.
2. (Optional) Log into the database locally using `mysql -u root -p` to verify that it accepts connections.
3. Check the KodeKloud validation button to ensure the Nautilus application can communicate with the database.

## KEY TAKEAWAYS

* **Logs are your best friend:** Blindly guessing why a service is down can waste hours. Always check `systemctl status` and `journalctl` first.
* **Service Accounts:** Database engines (like MariaDB or PostgreSQL) run under specific service accounts (e.g., the `mysql` user). If they cannot read or write to their own data directories due to permission/ownership changes, the service will crash on startup.

## USEFUL COMMAND FLAGS

* `-u` (`journalctl`): Filters the system logs by a specific unit (e.g., `-u mariadb`).
* `-xe` (`journalctl`): Jumps to the **e**nd of the log and provides **x**tra explanation if available.
* `-R` (`chown`): Recursively changes the ownership of a directory and all of its contents.

## WHAT TO WATCH OUT FOR

* **Do not reinstall MariaDB:** Reinstalling or initializing the database with `mysql_install_db` will likely destroy existing data and instantly fail the task. Fix the environment, don't pave over it.
* **Configuration typos:** If the logs don't indicate a permissions issue, check `/etc/my.cnf` for typos (e.g., a misspelled port or bind-address).

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# 1. SSH into the database server (adjust user/host as provided in your task details)
ssh peter@stdb01

# 2. Switch to root for troubleshooting
sudo -i

# 3. Check the status of MariaDB to confirm it is down
systemctl status mariadb

# 4. Check the logs to find the exact failure reason (usually a permissions error)
journalctl -u mariadb -xe
sudo tail -n 50 /var/log/mariadb/mariadb.log

2026-05-30 11:38:04 0 [ERROR] mariadbd: Cant create/write to file '/run/mariadb/mariadb.pid' (Errcode: 13 "Permission denied")
2026-05-30 11:38:04 0 [ERROR] Cant start server: cant create PID file: Permission denied

# 5. Fix the ownership of the MySQL data directory
chown -R mysql:mysql /var/lib/mysql

[root@stdb01 mariadb]# sudo chown -R mysql:mysql /run/mariadb
[root@stdb01 mariadb]# sudo chmod 755 /run/mariadb
[root@stdb01 mariadb]# systemctl start mariadb

# 6. Start the service
systemctl start mariadb

# 7. Enable the service to start on boot
systemctl enable mariadb

# 8. Verify the service is now actively running
systemctl status mariadb

```

```
errorlog
May 30 11:38:02 stdb01 systemd[1]: Starting MariaDB 10.5 database server...
░░ Subject: A start job for unit mariadb.service has begun execution
░░ Defined-By: systemd
░░ Support: https://access.redhat.com/support
░░ 
░░ A start job for unit mariadb.service has begun execution.
░░ 
░░ The job identifier is 10671.
May 30 11:38:02 stdb01 mariadb-prepare-db-dir[5880]: Initializing MariaDB database
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: Two all-privilege accounts were created.
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: One is root@localhost, it has no passwo>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: be system 'root' user to connect. Use, >
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: The second is mysql@localhost, it has n>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: you need to be the system 'mysql' user >
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: After connecting you can set the passwo>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: able to connect as any of these users w>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: See the MariaDB Knowledgebase at https:>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: Please report any problems at https://m>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: The latest information about MariaDB is>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: Consider joining MariaDB's strong and v>
May 30 11:38:04 stdb01 mariadb-prepare-db-dir[5943]: https://mariadb.org/get-involved/
May 30 11:38:04 stdb01 systemd[1]: mariadb.service: Main process exited, code=exited, status>
░░ Subject: Unit process exited
░░ Defined-By: systemd
░░ Support: https://access.redhat.com/support
░░ 
░░ An ExecStart= process belonging to unit mariadb.service has exited.
░░ 
░░ The process' exit code is 'exited' and its exit status is 1.
May 30 11:38:04 stdb01 systemd[1]: mariadb.service: Failed with result 'exit-code'.
░░ Subject: Unit failed
░░ Defined-By: systemd
░░ Support: https://access.redhat.com/support
░░ 
░░ The unit mariadb.service has entered the 'failed' state with result 'exit-code'.
May 30 11:38:04 stdb01 systemd[1]: Failed to start MariaDB 10.5 database server.
░░ Subject: A start job for unit mariadb.service has failed
░░ Defined-By: systemd
░░ Support: https://access.redhat.com/support
░░ 
░░ A start job for unit mariadb.service has finished with a failure.
░░ 
░░ The job identifier is 10671 and the job result is failed.
```