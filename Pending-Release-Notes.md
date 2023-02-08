## Bug Fixes

- Fixed an issue with tiered setup where front-end nodes were also bootstrapping OpenSearch. We updated the cookbooks so that the front-end nodes no longer bootstrap OpenSearch. Migration steps added in upgrade document (https://docs.chef.io/server/upgrades/#release-specific-steps)

## Updated Components

- Updated OpenSearch from 1.3.6 to 1.3.7.