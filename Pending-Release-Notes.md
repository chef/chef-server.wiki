## Upgrade Notes

Upgrading to Chef Infra Server 14 will require a reindex operation for most users. We expect this reindex operation to take on the order of XXX for XXX nodes. However, this estimate can be substantially impacted by the hardware your server is running on and the complexity of your Chef data.

Please see XXXXX for upgrade instructions.

## Improvements

- Elasticsearch-based search indexing: Chef Infra Server now uses Elasticsearch as its search index. Solr and RabbitMQ, which supported the older search indexing pipeline, have been removed. Hosted Chef and some of Chef Infra Server's largest customers have already been using the Elasticsearch-based search indexing for some time. The simplified indexing pipeline should reduce the operational complexity of Chef Infra Server.

- Erlang 22: All Erlang components now run on Erlang 22. This upgrade sets the groundwork for new features and bug fixes currently in development.

- Improved Indexing Metrics: The /_stats API endpoint now returns metrics about search indexing. These new metrics should allow
  us to more easily investigate problems that users report with search indexing.

- Integration Testing: In Chef Server 13.2, we added a new integration testing pipeline. We've further improved this pipeline, expanding the testing scenarios and improving the fidelity of the existing scenarios.

- Added new `check-config` command to `chef-server-ctl` which only runs the configuration portion of the reconfigure cookbooks and preflight checks.

## Bug Fixes

- Reduce API errors caused by a change to the HTTP library used in Erchef. We are still investigating further sources of errors from this library.

- Expand the cases where we can gracefully report errors that result from a `chef-server-ctl reindex`.

- Fix a bug that prevented API Signing version 1.2 from working with FIPS-enabled Chef Infra Servers.

- Update Nginx ssl configuration format to avoid warnings in the log.

- Restrict permissions on the dhparams.pem file used by Nginx.

## Incompatibilities

- The /controls API endpoint now always returns HTTP 410 Gone. The /controls API endpoint was used by Chef Infra Client's audit mode. This feature was removed in Chef Infra Client 15. In Chef Infra Client 14, this change will produce a non-fatal error that results in the audit log being written to disk. The endpoint was disable as it requires RabbitMQ to work. The main consumer of this endpoint was Chef Analytics, which has been end-of-life since December 31, 2018.

- The Chef Server no longer sends data to Chef Analytics. Chef Analytics was declared end-of-life on December 31, 2018.

- Chef Reporting's default configuration is incorrect for the new Elasticsearch-based indexing. Chef Reporting was declared end-of-life on December 31, 2018.

- The Chef Server will no longer send data to Chef Automate 1.x via the actions queue. The Chef Server still sends data to Chef Automate 2 and Chef Automate 1.x via the data-collector endpoint. Chef Automate 1.x was declared end-of-life on December 31, 2019.

## Component Version Changes

*Updated Components*

* libiconv (1.15 -> 1.16)
* pcre (8.38 -> 8.44)
* cacerts (2019-10 -> 2020-07)
* openssl (1.0.2u -> 1.0.2w)
* openresty (1.15.8.1 -> 1.17.8.2)
* veil-gem (58373899 -> 2875f29d)
* erlang (20.3.8.9 -> 22.2)
* server-open-jre (11.0.4+1 -> 11.0.7+1)
* ohai (d78fd24c -> 0b8b5ccf)
* liblzma (5.2.4 -> 5.2.5)
* libarchive (3.4.2 -> 3.4.3)
* chef (3fe96500 -> 20230f04)
* knife-opc (5a3a804b -> dd17d445)
* knife-ec-backup (61b8c43f -> 1f397622)
* chef_fixie (04c686ac -> e445b2d7)

*Removed Components*

* rabbitmq (3.6.15)
* server-jre (8u202)
* opscode-solr4 (4.10.4)
* opscode-expander
## Contributors
* Thomas J. Gallen
* rjhornsby
* Prajakta Purohit
* Lincoln Baker
* Steven Danna
* Marc Paradise
* Christopher A. Snapp
* Bryan McLellan
* Tim Smith
* Stephan Renatus
* Seth Chisamore
* IanMadd
* Jay Mundrawala