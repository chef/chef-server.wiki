## Support for external Elasticsearch 7 installs

New installations of Chef Infra Server can now use external Elasticsearch 7 installations. Chef Infra Server will automatically detect the version of Elastisearch, so no additional configuration is necessary. We do not currently support upgrading the embedded Elasticsearch or existing external Elasticsearch installations to 7. This functionality is currently under development and will ship in a future release.

## Security

- The `opscode` user which runs Chef Infra Server is no longer configured with an interactive shell.
- Updating a user e-mail address in `oc-id` has been disabled as e-mail verification was not being performed in this update process.
- The embedded Elasticsearch server has been updated from 6.8.12 to 6.8.14 to resolve [CVE-2020-7021](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-7021)