## Security

### Elasticsearch 6.0.21

Elasticsearch has been updated from 6.0.18 to 6.0.21 to resolve CVE-2021-44228 (Log4j remote code execution). Elastic has stated that Elasticsearch is not vulnerable to CVE-2021-44228, but they have removed JNDI lookups by setting `log4j2.formatMsgNoLookups` and patching log4j to remove the `JndiLookup` class entirely.

### Redis 5.0.14

Redis has been updated from 5.0.7 to 5.0.14 to resolve the following CVEs:

* CVE-2021-41099
* CVE-2021-32762
* CVE-2021-32687
* CVE-2021-32675
* CVE-2021-32672
* CVE-2021-32628
* CVE-2021-32627
* CVE-2021-32626
* CVE-2021-32761
* CVE-2021-21309

### OpenJDK 11.0.13+8

OpenJDK has been updated from 11.0.11+7 to 11.0.13+8 to resolve the following CVEs:

* CVE-2021-35550
* CVE-2021-35565
* CVE-2021-35556
* CVE-2021-35559
* CVE-2021-35561
* CVE-2021-35564
* CVE-2021-35567
* CVE-2021-35578
* CVE-2021-35586
* CVE-2021-35603

## Packaging

### RHEL 8 Build ID

Chef Infra Server packages no longer install a build ID file that would prevent installing other Chef packages such as Infra Client.
