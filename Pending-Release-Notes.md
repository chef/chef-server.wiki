## Security Improvements
### KeyDB to Valkey migration  
We replaced KeyDB with Valkey to resolve the following CVEs:
- CVE-2025-49844  

This change doesn’t require any configuration change and the service name has been kept unchanged too. For more information about Valkey, see the [Valkey documentation](https://valkey.io/topics/).  

### Ruby Rack 
Updated Ruby rack to v3.2.4 which resolves:
- CVE-2025-61919  
- CVE-2025-61780  
- CVE-2025-58767  

## Bug Fixes
- Fixed an issue which was causing `gather-logs` command to fail with check_version_conflict error ([#4127](https://github.com/chef/chef-server/pull/4127))
- The command to show the user details is fixed. ([#4132](https://github.com/chef/chef-server/pull/4132))

## Service versions
This release uses:

- OpenResty 1.27.1.2
- OpenJRE 17.0.9+9
- PostgreSQL 13.22.tuxcare.1.0.1
- OpenSearch 1.3.20-tuxcare-1.0.2
- Rack 3.2.4

