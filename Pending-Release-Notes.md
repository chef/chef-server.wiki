## New Features

- Upgraded Erlang to 24.3.2 and all the dependent repositories. The BeamAsm JIT-compiler has been added and will give a significant performance boost for many applications.

## Improvements

- Fixed an issue where Chef Infra Server failed to reindex nodes with SSL-enabled Nginx using `chef-server-ctl reindex --all-orgs` and managed with Chef Automate because SSL certificates were not sent.
- Updated gather logs to include OpenSearch logs. SLES packages are also included in the gather logs. Detecting the OS name and version has been standardized to read from the `os_release` file.

## Security

### Erlang 

- CVE-2020-35733
- CVE-2020-25623

### Git

- CVE-2022-29187

### OpenSearch

- CVE-2022-35980

### OpenJDK

- CVE-2022-34169
- CVE-2022-21541