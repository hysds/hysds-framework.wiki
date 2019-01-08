# Export HySDS package from a cluster
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

## Prerequisites
- You have a HySDS cluster with a `ci` instance that has built and deployed a PGE from a repository or has previously imported a HySDS package.

## On your `mozart` instance
1. List all HySDS packages installed in your cluster:
   ```
   sds pkg ls
   ```
   For example:
   ```
   $ sds pkg ls
   container-hysds_spyddder-man:develop
   container-hysds_lightweight-jobs:master
   container-hysds_giant_time_series:master
   container-aria-hysds_usgs_neic:master
   ```
1. Export the HySDS package you want:
   ```
   cd /tmp
   sds pkg export <package>
   ```
   This will create a HySDS package tarball:
   ```
   $ cd /tmp
   $ sds pkg export container-hysds_lightweight-jobs:master
   $ ls
   container-hysds_lightweight-jobs:master.sdspkg.tar
   ```
1. Done. The HySDS package tarball can be now be used to import into other HySDS clusters.
1. (optional) Note any pertinent `datasets.json` configurations that may need to be adapted into the HySDS cluster. The HySDS package tarball may contain job types that create HySDS datasets and without the pertinent `datasets.json`, `verdi` workers will not be able to recognize them.
