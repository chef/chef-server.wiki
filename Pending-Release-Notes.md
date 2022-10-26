## New Features
- Chef Infra server now supports AWS SigV4. The SigV4 is a process to add authentication information to AWS API requests sent by HTTP.
## Improvements
- Updated gather logs to include Chef Infra server upgrade version history into `chef-version-history.txt`
## Bug Fixes
- Fixed a bug with `knife user create` allowing the creation of users with the "same" email address but with varying capitalization, so this.user@organization.com and This.User@organization.com can both be "separate" users even though in reality we know this would be the same mailbox and person.
- Fized an issue with `/usr/bin/knife tidy server clean --backup-path /tmp/reports --yes` which is removing needed/required/used cookbook versions.
## Security
### OpenSearch
- CVE-2022-22971: Spring Framework DoS with STOMP over WebSocket
