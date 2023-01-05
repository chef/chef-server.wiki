## Improvements
- Updated Chef Infra Erlang rebar3 build tool from 3.6.2 to 3.20.0 for better packaging and deployments of Erlang Applications.

## Packaging
### Habitat Package Updates 
- The Habitat packages of Chef Infra Server are now built against the Erlang 24 version.

## Bug Fixes
- Fixed an issue with Automate where `s3_url_type` configuration defaults to `path` if not set.
- Now `chef-server-ctl reindex` reads `nginx[ssl_port]` from the configuration which fixes an issue when the `nginx[ssl_port]` is not set to default port(443).

## Updated Components
* liblzma (5.2.6 -> 5.2.7)
* python (3.10.5 -> 3.11.0)
* bash (5.1.16 -> 5.2.9)
* popt (1.18 -> 1.19)

## Security
### Python
* CVE-2022-45061: An unnecessary quadratic algorithm exists in one path when processing some inputs to the IDNA (RFC 3490) decoder.
* CVE-2022-42919: Allows local privilege escalation in a non-default configuration.
* CVE-2022-37454: An integer overflow and resultant buffer overflow that allows attackers to execute arbitrary code.