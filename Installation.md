# Installation
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

## Prerequisites
- You should already have provisioned 5 instances each designated for a particular HySDS component. If they are not provisioned to you by an administrator, you can provision them yourself using our puppet modules:
  1. `mozart` - https://github.com/hysds/puppet-mozart
  1. `metrics` - https://github.com/hysds/puppet-metrics
  1. `grq` - https://github.com/hysds/puppet-grq
  1. `factotum` - https://github.com/hysds/puppet-factotum
  1. `ci` - https://github.com/hysds/puppet-cont_int
- Ensure that the same SSH keypair is used for all 5 of the instances.

## Install HySDS framework on each instance
The latest releases are here: https://github.com/hysds/hysds-framework/releases.
Each was taken from the latest head state of all repos at time of release.

### Install HySDS framework on mozart
1. Log into your `mozart` instance
   ```
   ssh -i <PEM file> ops@<mozart IP>
   ```
1. Create ssh private/public keys for automating deployment and append the contents of the public key generated to ~/.ssh/authorized_keys
   ```
   ssh-keygen -t rsa
   cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
   ```
1. Copy the PEM file that you used to log into the `mozart` instance into ~/.ssh directory. You can use scp to transfer the file:
   ```
   scp -i <PEM file> <PEM file> ops@<mozart IP>:~/.ssh
   ```
1. Ensure the permissions on the PEM file are readable by your account only:
   ```
   chmod 400 <PEM file>
   ```
1. If there's a `mozart` directory already under you home directory, move or remove it:
   ```
   mv ~/mozart ~/mozart.orig

   or 

   rm -rf ~/mozart
   ```
1. Clone the HySDS framework repository and enter it
   ```
   cd $HOME
   git clone https://github.com/hysds/hysds-framework.git
   cd hysds-framework
   ```
1. Select the HySDS framework release tag you'd like to install for mozart
   ```
   $ ./install.sh mozart
   HySDS install directory set to /home/ops/mozart
   New python executable in /home/ops/mozart/bin/python
   Installing Setuptools............................................done.
   Installing Pip...................................................done.
   Created virtualenv at /home/ops/mozart.
   [2017-08-09 19:25:37,789: INFO/main] Github repo URL: https://xxxxxxxx@github.com/api/v3/repos/hysds/hysds-framework/releases
   [2017-08-09 19:25:37,798: INFO/_new_conn] Starting new HTTPS connection (1): github.com
   No release specified. Use -r RELEASE | --release=RELEASE to install a specific release. Listing available releases:
   v2.0.0-beta.3
   v2.1.0-beta.0
   v2.1.0-beta.1
   v2.1.0-beta.2
   v2.1.0-beta.3
   v2.1.0-beta.4
   ```
1. Install the HySDS release you want to install (e.g. v2.1.0-beta.1) for the mozart component
   ```
   $ ./install.sh mozart -r <release>

   e.g.
   
   $ ./install.sh mozart -r v2.1.0-beta.4
   ```
   You could also install the development version which pulls the master branch of each HySDS repo:
   ```
   $ ./install.sh mozart -d
   ```
### Next Steps
Now that you have the HySDS framework installed on your cluster's mozart instance, continue on to **[[Cluster Setup]].**
