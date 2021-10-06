## New Features
-
## Improvements

- Improved logging in `chef-server-ctl reconfigure`.

## Bug Fixes

- Fixed a failure to install server add-ons on Amazon Linux 2.

## Security

### Nokogiri

Nokogiri has been updated from 1.11.7 to 1.12.5 in order to resolve CVE-2021-41098. This CVE did not impact Chef Infra Server, but would show up on vulnerability scanners.
