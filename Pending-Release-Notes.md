## Bug Fixes

- Resolves restore failures by adding retries to the Elasticsearch, Redis, and NGINX service starts.
- Improves error messages for failed Elastisearch reindexing.
- Resolves failures on FIPS-enabled systems during upgrades from Chef Infra Server 13 to 14.

## Updated Components

### Elasticsearch 6.8.18

Updates the embedded Elasticsearch to 6.8.16 to resolve multiple bugs. See the [Elasticsearch 6.8.16](https://www.elastic.co/guide/en/elasticsearch/reference/6.8/release-notes-6.8.16.html) release notes for a complete list of changes.

### HAProxy 1.8

Updates the HAProxy used by Chef Infra Server for HA configurations with Chef Backend from 1.6 to 1.8. This update includes performance and bug fixes. See the [HAProxy 1.8 Changelog](https://www.haproxy.org/download/1.8/src/CHANGELOG) for a complete list of changes.

## Security

### Rails

Updates the Rails engine used by the `oc-id` component to resolve the following CVEs:

- [CVE-2019-5418](https://nvd.nist.gov/vuln/detail/CVE-2019-5418)
- [CVE-2019-5419](https://nvd.nist.gov/vuln/detail/CVE-2019-5419)
- [CVE-2020-8163](https://nvd.nist.gov/vuln/detail/CVE-2020-8163)

### OpenResty 1.19.3.2

The OpenResty engine has been updated to 1.19.3.2 to resolve [CVE-2021-23017](https://nvd.nist.gov/vuln/detail/CVE-2021-23017)

### Adopt OpenJDK 11.0.11

Updates the Adopt OpenJDK runtime used by Elasticsearch to 11.0.11. This update includes the following security enhancements:

- JDK-8244473: Contextualize registration for JNDI
- JDK-8244543: Enhanced handling of abstract classes
- JDK-8249906, [CVE-2021-2163](https://nvd.nist.gov/vuln/detail/CVE-2021-2163): Enhance opening JARs
- JDK-8250568, [CVE-2021-2161](https://nvd.nist.gov/vuln/detail/CVE-2021-2161): Less ambiguous processing
- JDK-8253799: Make lists of normal filenames
- JDK-8257001: Improve Http Client Support

### Locking E-mail Updates

The new Chef Infra Server configuration option `allow_email_update_only_from_manage` allows you to restrict users to updating email addresses to Chef Manage instead of allowing email address updates with knife. Chef Manage provides additional validation for email addresses.

### Updated Error Messages

Removes the disclosure of OpenResty as the underlying server in Chef Infra Server API HTTP error messages. This change improves security by it more difficult to fingerprint an unknown server as a Chef Infra Server.