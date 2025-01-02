## Improvements
- Issue with 10000 nodes cap in knife search is resolved.
> Added config "**track_total_hits**" which will allow the user to fetch more than 10,000 records via ```knife search``` . This config supports ```knife tidy server report``` where nodes are more than 10000.


## Dependency updates

### Ruby
Updated Ruby to 1.3.6 to resolve the following CVEs:
* CVE-2024-27280

### PostgreSQL
Updated PostgreSQL to 13.18 resolve the following CVEs:
* CVE-2024-7348

### Opensearch
Updated opensearch to 1.3.20 to resolve the following CVEs:
* CVE-2024-22243
* CVE-2024-38808
* CVE-2024-38809

### Chef-client
Updated chef-client to 18.6.1.