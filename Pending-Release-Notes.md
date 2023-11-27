
## Bug Fixes
- This release resolves missing knife binary in /opt/opscode/bin directory introduced in Chef Infra Server 15.8.0.  In order to use knife the included knife, `/opt/opscode/bin` should be the first entry in `PATH`

## Security
Updated rack to 2.2.6.4 fix below CVE's
* CVE-2023-27539
* CVE-2023-27530
