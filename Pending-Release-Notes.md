## New Features
- Added rhel-8 builders and testers in the adhoc pipeline.
## Improvements
- Removed the unsupported migration scripts which were used for Chef Infra Server versions lesser than 12.17.15
- Removed the Opscode Chef Mover service which was used before 12.17.15 for better code readability.
## Bug Fixes
- Fixed the bug for external opensearch configuration. (elasticsearch['enable'] = false)

