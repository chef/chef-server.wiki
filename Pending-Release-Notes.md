## Bug Fixes

- Resolved Bifrost database growing issue. The `chef-server-ctl cleanup-bifrost` script cleaned up the `authz_id`'s for the users. As a part of the creation process, `authz_id`'s are also created to the sandbox associated with the creation of the user. Going forward the `chef-server-ctl cleanup-bifrost` script will clean up the orphaned `authz_id` created for the sandbox along with those for the users. The script can be evoked with `chef-server-ctl cleanup-bifrost`. For more information please refer to the [documentation](https://docs.chef.io/server/ctl_chef_server/#cleanup-bifrost).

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
