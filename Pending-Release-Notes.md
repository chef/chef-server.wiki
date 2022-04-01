## New Features

### External OpenSearch Support

Chef Infra Server now supports external OpenSearch for indexing. As of Elasticsearch 7.11 (in February 2021), Elastic changed the license of Elasticsearch products to the Elastic License v2 (ELv2) and SSPL.

## Improvements

- Introduced partial reindexing of an organization using `chef-server-ctl reindex-opc-piecewise`. Now you can partially reindex a node, role, environment, client, or databag.

- Added preflights to identify Elasticsearch's `read_only_allow_delete` setting in an index. This will fix problems where `knife search` does not return the expected results after a reindex.

## Security

### PostgreSQL

Updated PostgreSQL from 13.5 to 13.6.

### Elasticsearch

Added additional cleanup steps to remove Log4j vulnerable libraries that may be present on some setups.
