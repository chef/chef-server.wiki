1. Restore on the follower
1. Restore on the leader
2. Remove one node from the cluster
3. Remove 2 nodes from the cluster
4. Creating the single node cluster manually

# Steps taken to test backup and restore
### create a umbrella for backup

`SCENARIO=chef-backend PLATFORM=ubuntu-18.04 INSTALL_VERSION=14.11.31 UPGRADE_VERSION=14.11.36 BACKEND_VERSION=2.2.0 ENABLE_IPV6=false ENABLE_ADDON_PUSH_JOBS=false ENABLE_GATHER_LOGS_TEST=false ENABLE_PEDANT_TEST=false ENABLE_PSQL_TEST=false ENABLE_SMOKE_TEST=false ENABLE_IPV6=false make apply`

### add data

`chef-server-ctl user-create -f /tmp/admin.pem admin Admin User admin@example.com password; chef-server-ctl org-create -f /tmp/test-validator.pem test Test; chef-server-ctl org-user-add test admin;`

`mkdir ~/.chef; cp /tmp/admin.pem ~/.chef/; vi ~/.chef/knife.rb`

`export PATH=$PATH:/opt/opscode/embedded/bin; knife ssl fetch; knife node create FOO -d; knife node create Foo -d; knife node create foo -d; knife node create bar -d;`

`chef-server-ctl user-list; chef-server-ctl org-list; knife node list;`

### take a back up on the follower
`chef-server-ctl backup`

### do the restore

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

### but the status was as follows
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

### tried cluster join from the other follower node

1. need to copy the /etc/chef-backend/chef-backend-secrets.json of first node to /tmp/chef-backend-secrets.json of joining node
2. `chef-backend-ctl cleanse`
3. `chef-backend-ctl join-cluster --accept-license --yes --quiet 10.0.0.181 -p 10.0.12.52 -s /tmp/chef-backend-secrets.json`

### tried to connect to the remaining node
1. This is the leader node of the previous cluster.
2. Tried the same steps but got the following error.
```
root@ip-10-0-1-226:~# 
root@ip-10-0-1-226:~# chef-backend-ctl join-cluster --accept-license --yes --quiet 10.0.0.181 -p 10.0.1.226 -s /tmp/chef-backend-secrets.json
Generating configuration...done
Getting peer data from cluster...FAILED

      Failed to open TCP connection to 10.0.0.181:2379 (No route to host - connect(2) for "10.0.0.181" port 2379)

      
      The stack trace can be found in "/tmp/chef-backend-join-cluster-stacktrace.log"

An error occurred during this operation:


      Failed to open TCP connection to 10.0.0.181:2379 (No route to host - connect(2) for "10.0.0.181" port 2379)

      
      The stack trace can be found in "/tmp/chef-backend-join-cluster-stacktrace.log"
root@ip-10-0-1-226:~# 
root@ip-10-0-1-226:~# 
root@ip-10-0-1-226:~# cat /tmp/chef-backend-join-cluster-stacktrace.log
Exception of type Errno::EHOSTUNREACH occurred at 2022-01-11 06:52:24 +0000

/opt/chef-backend/embedded/lib/ruby/2.6.0/net/http.rb:949:in `rescue in block in connect'
/opt/chef-backend/embedded/lib/ruby/2.6.0/net/http.rb:946:in `block in connect'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:93:in `block in timeout'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:103:in `timeout'
/opt/chef-backend/embedded/lib/ruby/2.6.0/net/http.rb:945:in `connect'
/opt/chef-backend/embedded/lib/ruby/2.6.0/net/http.rb:930:in `do_start'
/opt/chef-backend/embedded/lib/ruby/2.6.0/net/http.rb:919:in `start'
/opt/chef-backend/embedded/lib/ruby/2.6.0/net/http.rb:1470:in `request'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/etcd-0.3.0/lib/etcd/client.rb:111:in `api_execute'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:364:in `block (2 levels) in request'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:93:in `block in timeout'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:33:in `block in catch'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:33:in `catch'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:33:in `catch'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:108:in `timeout'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:363:in `block in request'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:284:in `block in with_connection'
/opt/chef-backend/embedded/lib/ruby/2.6.0/timeout.rb:76:in `timeout'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:282:in `with_connection'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:357:in `request'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:329:in `get'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:219:in `members_raw'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/connectors/etcd_connector.rb:170:in `member_client_hosts'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/command/join-cluster.rb:120:in `block in run'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/task_list_renderer.rb:55:in `block (2 levels) in run_tasks'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/task_list_renderer.rb:124:in `do_task'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/task_list_renderer.rb:54:in `block in run_tasks'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/task_list_renderer.rb:53:in `upto'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/task_list_renderer.rb:53:in `each'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/task_list_renderer.rb:53:in `run_tasks'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/command/join-cluster.rb:136:in `run'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/ctl.rb:354:in `run_with_pretty_errors'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/ctl.rb:335:in `run_subcommand'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/lib/libcb/ctl.rb:268:in `run'
/opt/chef-backend/embedded/lib/ruby/gems/2.6.0/gems/libcb-0.1.0/bin/chef-backend-ctl:15:in `<top (required)>'
/usr/bin/chef-backend-ctl:86:in `load'
/usr/bin/chef-backend-ctl:86:in `<main>'
root@ip-10-0-1-226:~# 
root@ip-10-0-1-226:~#
```

### status from the leader of new cluster

```
root@ip-10-0-10-189:~# 
root@ip-10-0-10-189:~# chef-backend-ctl status
Service        Local Status         Time in State  Distributed Node Status                     
leaderl        running (pid 10560)  0d 0h 37m 42s  leader: 1; waiting: 0; follower: 1; total: 2
epmd           running (pid 10410)  0d 0h 37m 53s  status: local-only                          
etcd           running (pid 10352)  0d 0h 37m 55s  health: green; healthy nodes: 2/2           
postgresql     running (pid 10631)  0d 0h 37m 40s  leader: 1; offline: 0; syncing: 0; synced: 1
elasticsearch  running (pid 10440)  0d 0h 37m 52s  state: green; nodes online: 2/2             

System  Local Status                                          Distributed Node Status          
disks   /var/log/chef-backend: OK; /var/opt/chef-backend: OK  health: green; healthy nodes: 2/2
root@ip-10-0-10-189:~# 
root@ip-10-0-10-189:~# 
root@ip-10-0-10-189:~# chef-backend-ctl cluster-status
Name            IP           GUID                              Role      PG        ES          Blocked      Eligible
ip-10-0-10-189  10.0.10.189  e62b212424b293375261e5d5ce0bf81e  leader    leader    master      not_blocked  true    
ip-10-0-4-86    10.0.4.86    8d7db929361e812c3e0964f17b90096a  follower  follower  not_master  not_blocked  true    
root@ip-10-0-10-189:~# 
```

### got the following error on the front end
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

### after chef-server-ctl cleanse on the FE
```
root@ip-10-0-10-49:~# 
root@ip-10-0-10-49:~# chef-server-ctl user-list; chef-server-ctl org-list;
ERROR: CONFIGURATION ERROR:Specified config file /etc/opscode/pivotal.rb does not exist
ERROR: CONFIGURATION ERROR:Specified config file /etc/opscode/pivotal.rb does not exist
root@ip-10-0-10-49:~# 
root@ip-10-0-10-49:~#
```