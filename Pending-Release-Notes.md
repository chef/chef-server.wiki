## Improvements

- Removed unsupported migration scripts that were used before Chef Infra Server 12.17.15.
- Removed the opscode-chef-mover service, which was used before Chef Infra Server 12.17.15, for better code readability.
- Added Builders and testers for el-8.

## Bug Fixes

- Fixed an external OpenSearch indexing issue. With the configuration of `elasticsearch['enable'] = false` it was failing to create the index in OpenSearch.

### Perl
- Updated the perl from 5.18.1 to 5.34.0