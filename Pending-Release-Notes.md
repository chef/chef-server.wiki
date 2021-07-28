## Bug Fixes

- This release resolves a regression introduced in Chef Infra Server 14.6. This regression in the Chef Identify (oc-id) component prevented private Supermarket installations from authenticating with Chef Infra Server.

## Enhancements

### chef-server-ctl gather-logs

`chef-server-ctl gather-logs` now provides additional information to the Chef support team for troubleshooting issues.

### Rails 6.1

The Rails engine used in Chef Identify (oc-id) has been updated from 6.0 to 6.1 to enable new capabilities.

## Security Improvements

### omniauth

The `omniauth` gem used in Chef Identify (oc-id) has been updated to 2.0.4 to resolve [CVE-2015-9284](https://nvd.nist.gov/vuln/detail/CVE-2015-9284)

## Packaging Improvements

### RPM Package Digests

The file digest in Chef Infra Server RPM packages has been updated from MD5 to SHA256 to prevent failures installing on some FIPS-enabled systems.
