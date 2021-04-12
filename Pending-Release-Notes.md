* Require TLSv1.2 on Chef Infra Clients by default (requires Chef Client 10.16.4 or later on Linux / 12.8+ on Windows)
* Add packages for Amazon Linux 2
* Remove the externally exposed Bifrost port
* openresty to 1.19.3.1
* Reindexing will now gracefully fail if there isn't 2.2 times the current ES data free on disk before attempting the reindex
* Removed Ubuntu 16.04 packages
* Ubuntu packages now work on FIPS systems
