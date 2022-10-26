## New Features
- Chef Infra Server now uses AWS SigV4 when connecting to S3. SigV4 is the process to add authentication information to AWS API requests sent by HTTP.
- Chef Infra Server can now use virtual hosted URLs when connecting to S3.
- Added new optional setting `s3_path_or_vhost` for specifying URL style when connecting to S3.
## Improvements
- Updated gather logs to include Chef Infra Server upgrade version history into `chef-version-history.txt`
## Bug Fixes
- Fixed a bug with `knife user create` allowing the creation of users with the "same" email address but with varying capitalization, so this.user@organization.com and This.User@organization.com can both be "separate" users even though in reality we know this would be the same mailbox and person.
- Fixed an issue with `/usr/bin/knife tidy server clean --backup-path /tmp/reports --yes` which was removing needed cookbook versions.
## Security
### OpenSearch
- CVE-2022-22971: Spring Framework DoS with STOMP over WebSocket
- Open JRE 11.0.17 (need to include the CVE's fixed)