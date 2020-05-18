## New Features
-
## Improvements

- Elasticsearch:

  Replaced Apache Solr with Elasticsearch as the default internal search [service/engine/mechanism].

  Migration to Chef Infra Server 13.3 with an external Elasticsearch [setup/topology] is now automatically configured.

  Added additional Prometheus metrics, including HTTP latency, request counts, error counts, and batch insight.

- Chef Infra Server:

  Added new `check-config` command to `chef-server-ctl` which only runs the configuration portion of the reconfigure cookbooks and preflight checks (see [INSERT DOCS LINK]).

  Added `reindex-opc-piecewise` escript which allows the user to reindex a list of items or all items in a chef-object.

- Upgrades:

  Veil: 0.3.0 -> 0.3.3.

## Bug Fixes

- Handle reindexing failure cases.

## Backward Incompatibilities
-

