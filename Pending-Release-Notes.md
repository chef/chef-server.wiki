## Support for external Elasticsearch 7 installs

New installations of Chef Infra Server can now use external Elasticsearch 7 installations. We do not currently support upgrades from earlier versions of Elasticsearch to 7, but this functionality is currently in development.

## Security Improvements

- The `opscode` user which runs Chef Infra Server is no longer configured with an interactive shell.
- Updating a user e-mail address in `oc-id` has been disabled as e-mail verification was not being performed in this update process.
