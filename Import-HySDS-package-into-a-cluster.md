# Import HySDS package into a cluster
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

## Prerequisites
- You have previously exported a HySDS package from a cluster.

## On your `mozart` instance
1. List all HySDS packages installed in your cluster:
   ```
   sds pkg ls
   ```
   For example:
   ```
   $ sds pkg ls
   container-hysds_spyddder-man:develop
   ```
1. Copy over the exported HySDS package. For example if the HySDS package is on an S3 bucket:
   ```
   cd /tmp
   aws s3 cp s3://<my-bucket>/container-hysds_lightweight-jobs:master.sdspkg.tar .
   ```
1. Import the HySDS package:
   ```
   sds pkg import <package tarball>
   ```
   For example:
   ```
   $ ls 
   $ sds pkg import container-hysds_lightweight-jobs\:master.sdspkg.tar
   ```
1. Verify the HySDS package was imported:
   ```
   $ sds pkg ls
   container-hysds_spyddder-man:develop
   container-hysds_lightweight-jobs:master
   ```
1. Done. The HySDS package is now imported into your cluster.
1. (optional) Note any pertinent `datasets.json` configurations that may need to be adapted into the HySDS cluster. The HySDS package tarball may contain job types that create HySDS datasets and without the pertinent `datasets.json`, `verdi` workers will not be able to recognize them.
