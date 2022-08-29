## New Features
- Erlang upgraded to 24.3.2 and all the dependent repository. The BeamAsm JIT-compiler has been added and will give a significant performance boost for many applications.

## Improvements
- Sending ssl options to ibrowse in re-indexing script. This improvement is required for ssl enabled nginx in automate.
- Updated gather logs to include opensearch logs. SLES package are also included in the gather log. Detecting the OS name and version has been standardized to read from `os_release` file.

## Security
### Erlang 
- CVE-2020-35733, CVE-2020-25623
### Git
- CVE-2022-29187
### Opensearch
- CVE-2022-35980
### Openjdk
- CVE-2022-34169
- CVE-2022-21541