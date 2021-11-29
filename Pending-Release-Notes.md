## New Features


## Improvements

### chef-server-ctl MTLS Support

The `chef-server-ctl` command has been improved to support communication with the underlying Chef Infra Server API when MTLS is enabled. 

## Bug Fixes

- Log rotation failures introduced in Chef Infra Server 14.10 have been resolved.

## Performance

### chef-server-ctl reconfigure

The `chef-server-ctl reconfigure` command has been improved to execute faster by skipping unnecessary upgrade steps.


## Security

### Ruby 2.7.5

Ruby has been updated from 2.7.4 to 2.7.5 to resolve the following CVEs:

- CVE-2021-41817
- CVE-2021-41816
- CVE-2021-41819
