## Bug Fixes

- Resolved Bifrost database growing issue. Going forward there will be no orphaned `authz_id` created for the sandbox. For the existing orphaned `authz_id` created due to this bug, `chef-server-ctl cleanup-bifrost` has updated accordingly. The functionality of `chef-server-ctl cleanup-bifrost` has been extended to clean up object's `authz_id` along with the actor's `authz_id`

## Security

### OpenJDK JRE

Upgraded OpenJDK JRE from 11.0.14.1+1 to 11.0.15+10 to resolve the following CVEs:

- CVE-2022-21426
- CVE-2022-21434
- CVE-2022-21443
- CVE-2022-21449
- CVE-2022-21476
- CVE-2022-21496

### Redis

Upgraded Redis to 6.2.7 from 5.0.14 to resolve the following CVEs:

- CVE-2021-32761
- CVE-2021-32625
- CVE-2021-29478 
- CVE-2021-29477
- CVE-2021-21309
- CVE-2021-3470
- CVE-2020-21468
- CVE-2020-14147
