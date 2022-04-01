## New Features

### External OpenSearch Support
Chef Infra Server supports external OpenSearch for indexing. As of release 7.11 (in February 2021), Elastic changed the license of Elasticsearch products to the Elastic License v2 (ELv2) and SSPL.

## Improvements
- Introduced partial reindexing of the an organization `chef-server-ctl reindex-opc-piecewise`.Now we can reindex are node, role, environment, client, or DATABAG_NAME partially.
- Added preflights for identifying Elasticsearch `read_only_allow_delete` configuration to solve the `knife search` issue after reindex.

## Security

### PostgreSQL
Upgraded PostgreSQL to 13.6 version which improves indexing performance, pg_dump and pl/perl issues etc.

### Elasticsearch
Resolved log4j vulnerable libraries present sometimes after upgrade by adding cleanup changes.


