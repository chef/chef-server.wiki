1. Restore on the follower
1. Restore on the leader
2. Remove one node from the cluster
3. Remove 2 nodes from the cluster
4. Creating the single node cluster manually

## Steps taken to test backup and restore
1. create a umbrella for backup

`SCENARIO=chef-backend PLATFORM=ubuntu-18.04 INSTALL_VERSION=14.11.31 UPGRADE_VERSION=14.11.36 BACKEND_VERSION=2.2.0 ENABLE_IPV6=false ENABLE_ADDON_PUSH_JOBS=false ENABLE_GATHER_LOGS_TEST=false ENABLE_PEDANT_TEST=false ENABLE_PSQL_TEST=false ENABLE_SMOKE_TEST=false ENABLE_IPV6=false make apply`

2. add data

`chef-server-ctl user-create -f /tmp/admin.pem admin Admin User admin@example.com password; chef-server-ctl org-create -f /tmp/test-validator.pem test Test; chef-server-ctl org-user-add test admin;`

`mkdir ~/.chef; cp /tmp/admin.pem ~/.chef/; vi ~/.chef/knife.rb`

`export PATH=$PATH:/opt/opscode/embedded/bin; knife ssl fetch; knife node create FOO -d; knife node create Foo -d; knife node create foo -d; knife node create bar -d;`

`chef-server-ctl user-list; chef-server-ctl org-list; knife node list;`

3. take a back up on the follower
`chef-server-ctl backup`

4. do the restore

`chef-backend-ctl restore /var/opt/chef-backup/chef-backup-2022-01-07-11-52-19.tgz `

got the following error

```
Would you like to proceed? (y/n)
y
 ✓ Verifying backup has required components
 ✓ Verifying backup has required components
 ✓ Unpacking backup to temporary directory
 ✓ Removing existing data directoriest node
 ✓ Rewriting configuration for current node
 ✓ Restoring configuration cluster
 ✗ Create new Chef Backend cluster
   Restoring PostgreSQL data
   Starting up Chef Backendles
 ✓ Cleaning Up Temporary Files

An error occurred during this operation:

Restore failed:

    Timed out waiting for cluster to be ready.
root@ip-10-0-0-181:~# 
```

5. but the status was as follows
```
root@ip-10-0-0-181:~# 
root@ip-10-0-0-181:~# chef-backend-ctl cluster-status
Name           IP          GUID                              Role    PG      ES      Blocked      Eligible
ip-10-0-0-181  10.0.0.181  f27c650f666ae9b96782d71cb5536f35  leader  leader  master  not_blocked  true    
root@ip-10-0-0-181:~# 
root@ip-10-0-0-181:~# 
root@ip-10-0-0-181:~# 
root@ip-10-0-0-181:~# chef-backend-ctl status
Service        Local Status         Time in State  Distributed Node Status     
leaderl        running (pid 10212)  0d 0h 6m 21s   Error: no cluster configured
epmd           running (pid 10061)  0d 0h 6m 32s   Error: no cluster configured
etcd           running (pid 10004)  0d 0h 6m 34s   Error: no cluster configured
postgresql     running (pid 10281)  0d 0h 6m 19s   Error: no cluster configured
elasticsearch  running (pid 10091)  0d 0h 6m 31s   Error: no cluster configured

System  Local Status                                          Distributed Node Status          
disks   /var/log/chef-backend: OK; /var/opt/chef-backend: OK  health: green; healthy nodes: 1/1
root@ip-10-0-0-181:~# 
root@ip-10-0-0-181:~# 
```

6. tried cluster join from the other node

(need to copy the /etc/chef-backend/chef-backend-secrets.json of first node to /tmp/chef-backend-secrets.json of joining node )

`chef-backend-ctl join-cluster --accept-license --yes --quiet 10.0.0.181 -p 10.0.12.52 -s /tmp/chef-backend-secrets.json`

7. got the following error on the front end
```
root@ip-10-0-10-49:~# 
root@ip-10-0-10-49:~# chef-server-ctl user-list; chef-server-ctl org-list;
ERROR: Failed to authenticate to https://127.0.0.1:443 as pivotal with key /tmp/latovip20220107-18249-bmz2pc
Response:  Failed to authenticate as 'pivotal'. Ensure that your node_name and client key are correct.
ERROR: Failed to authenticate to https://127.0.0.1:443 as pivotal with key /tmp/latovip20220107-18253-1nllusz
Response:  Failed to authenticate as 'pivotal'. Ensure that your node_name and client key are correct.
root@ip-10-0-10-49:~# 
root@ip-10-0-10-49:~# 
```

8. after chef-server-ctl cleanse on the FE
```
root@ip-10-0-10-49:~# 
root@ip-10-0-10-49:~# chef-server-ctl user-list; chef-server-ctl org-list;
ERROR: CONFIGURATION ERROR:Specified config file /etc/opscode/pivotal.rb does not exist
ERROR: CONFIGURATION ERROR:Specified config file /etc/opscode/pivotal.rb does not exist
root@ip-10-0-10-49:~# 
root@ip-10-0-10-49:~#
```