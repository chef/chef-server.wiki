## New Features

### Elasticsearch HTTP Basic Authentication Support

Chef Infra Server can now be configured to use HTTP basic authentication against external Elasticsearch instances for improved security. To enable this authentication set the following attributes in your `chef-server.rb` config file and run `chef-server-ctl reconfigure`:

- ```opscode-erchef['search_auth_enabled'] = true```
- ```opscode-erchef['search_auth_username'] = 'example_username'```
- ```opscode-erchef['search_auth_password'] = 'example_password'```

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
