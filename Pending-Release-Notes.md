## Bug Fixes

- Add retries to the Elasticsearch, Redis, and NGINX service starts to resolve failures during restores.
- Chef Infra Server now provides more helpful error messages if reindexing fails.
- Failures when upgrading from Chef Infra Server 13.x to 14.x on FIPS enabled systems have been resolved.

## Updated Components

### Elasticsearch

The embedded Elasticsearch has been updated to 6.8.16 to resolve multiple bugs. See the [Elasticsearch 6.8.16](https://www.elastic.co/guide/en/elasticsearch/reference/6.8/release-notes-6.8.16.html) release notes for a complete list.

### HAProxy

The HAProxy used by Chef Infra Server when running in an HA configuration with Chef Backend has been updated from 1.6 to 1.8. This updated release includes a large number of performance and bug fixes. For a complete list of changes check the [HAProxy 1.8 Changelog](https://www.haproxy.org/download/1.8/src/CHANGELOG).

## Security

### Rails

The Rails engine used by in Chef Infra Server's oc-id component has been updated to resolve the following CVEs:

- [CVE-2019-5418](https://nvd.nist.gov/vuln/detail/CVE-2019-5418)
- [CVE-2019-5419](https://nvd.nist.gov/vuln/detail/CVE-2019-5419)
- [CVE-2020-8163](https://nvd.nist.gov/vuln/detail/CVE-2020-8163)

### OpenResty

The OpenResty engine has been updated to 1.19.3.2 to resolve [CVE-2021-23017](https://nvd.nist.gov/vuln/detail/CVE-2021-23017)

### Adopt OpenJDK

The Adopt OpenJDK runtime used to run Elasticsearch has been updated to 11.0.11 with the following security enhancements:

- JDK-8244473: Contextualize registration for JNDI
- JDK-8244543: Enhanced handling of abstract classes
- JDK-8249906, [CVE-2021-2163](https://nvd.nist.gov/vuln/detail/CVE-2021-2163): Enhance opening JARs
- JDK-8250568, [CVE-2021-2161](https://nvd.nist.gov/vuln/detail/CVE-2021-2161): Less ambiguous processing
- JDK-8253799: Make lists of normal filenames
- JDK-8257001: Improve Http Client Support

### Locking E-mail Updates

A new Chef Infra Server config option `allow_email_update_only_from_manage` allows you to force user e-mail updates to be routed through the Chef Manage UI instead of allowing users to update these e-mails in knife. This route provides additional validation on the updates.

### Updated Error Messages

Chef Infra Server API HTTP error messages such as 404 and 301 no longer disclose Openresty as the underlying server. This makes it harder to fingerprint an unknown server as being Chef Infra Server.