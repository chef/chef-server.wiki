## New Features

- The verbose option for the user list API now also includes the display_name attribute.

## Bug Fixes

- A bug in our pre-flight validation for Elasticsearch heap_size that resulted in a confusing error rather than a helpful validation warning has been fixed.

- We now explicitly set TMPDIR during Elasticsearch startup.  This should resolve Elasticsearch startup failures for some users who have temporary filesystems mounted with the `noexec` option and are using SELinux.

- We now retry in more cases when attempting to create the Elasticsearch index which should prevent upgrade failures for some users.

## Components
Updated Components
* elasticsearch (6.8.1 -> 6.8.12)

### Contributors

* Antima Gupta
* Bryan McLellan
* Prajakta Purohit
* Steven Danna



