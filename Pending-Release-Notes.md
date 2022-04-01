## New Features

### External Opensearch Support
Chef Infra Server supports external OpenSearch for indexing.

## Improvements
- Introduced partial reindexing of the an organization `chef-server-ctl reindex-opc-piecewise`.
- Added preflights for identifying Elasticsearch `read_only_allow_delete` configuration to solve the `knife search` issue after reindex.

## Security

### PostgreSQL
Upgraded PostgreSQL to 13.6 version.

### Elasticsearch
Added Clean up of log4j 2.11.1 version libraries after upgrade.


