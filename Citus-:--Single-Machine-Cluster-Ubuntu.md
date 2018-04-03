
This section describes the steps needed to set up [a single-node Citus cluster](https://docs.citusdata.com/en/stable/installation/single_machine_deb.html#post-install) on your own Linux 

### create three normal postgres instances

### Coordinator
```
postgres@citus:~$ initdb -D citus/coordinator
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.UTF-8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory citus/coordinator ... ok
creating subdirectories ... ok
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting dynamic shared memory implementation ... posix
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

WARNING: enabling "trust" authentication for local connections
You can change this by editing pg_hba.conf or using the option -A, or
--auth-local and --auth-host, the next time you run initdb.

Success. You can now start the database server using:

    pg_ctl -D citus/coordinator -l logfile start

postgres@citus:~$
```

### Worker1

```
postgres@citus:~$ initdb -D citus/worker1
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.UTF-8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory citus/worker1 ... ok
creating subdirectories ... ok
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting dynamic shared memory implementation ... posix
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

WARNING: enabling "trust" authentication for local connections
You can change this by editing pg_hba.conf or using the option -A, or
--auth-local and --auth-host, the next time you run initdb.

Success. You can now start the database server using:

    pg_ctl -D citus/worker1 -l logfile start

postgres@citus:~$
```


```
postgres@citus:~$ pg_ctl -D citus/coordinator -o "-p 9700" -l coordinator_logfile start
waiting for server to start.... done
server started
postgres@citus:~$ pg_ctl -D citus/worker1 -o "-p 9701" -l worker1_logfile start
waiting for server to start.... done
server started
postgres@citus:~$ pg_ctl -D citus/worker2 -o "-p 9702" -l worker2_logfile start
waiting for server to start.... done
server started
postgres@citus:~$ psql -p 9700 -c "CREATE EXTENSION citus;"
CREATE EXTENSION
postgres@citus:~$ psql -p 9701 -c "CREATE EXTENSION citus;"
CREATE EXTENSION
postgres@citus:~$ psql -p 9702 -c "CREATE EXTENSION citus;"
CREATE EXTENSION
postgres@citus:~$ psql -p 9700 -c "SELECT * from master_add_node('localhost', 9701);"
 nodeid | groupid | nodename  | nodeport | noderack | hasmetadata | isactive | noderole | nodecluster 
--------+---------+-----------+----------+----------+-------------+----------+----------+-------------
      1 |       1 | localhost |     9701 | default  | f           | t        | primary  | default
(1 row)

postgres@citus:~$ psql -p 9700 -c "SELECT * from master_add_node('localhost', 9702);"
 nodeid | groupid | nodename  | nodeport | noderack | hasmetadata | isactive | noderole | nodecluster 
--------+---------+-----------+----------+----------+-------------+----------+----------+-------------
      2 |       2 | localhost |     9702 | default  | f           | t        | primary  | default
(1 row)

postgres@citus:~$ psql -p 9700 -c "select * from master_get_active_worker_nodes();"
 node_name | node_port 
-----------+-----------
 localhost |      9701
 localhost |      9702
(2 rows)

postgres@citus:~$
```