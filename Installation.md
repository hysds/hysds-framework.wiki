# Installation
For definitions of terminology used, please refer to our [terminology reference](https://github.jpl.nasa.gov/hysds-org/hysds-framework/wiki/Docs#general-hysds-terminology).

## Prerequisites
- You should already have provisioned 5 instances each designated for a particular HySDS component. If they are not provisioned to you by an administrator, you can provision them yourself using our puppet modules:
  1. `mozart` - https://github.jpl.nasa.gov/hysds-org/puppet-mozart
  1. `metrics` - https://github.jpl.nasa.gov/hysds-org/puppet-metrics
  1. `grq` - https://github.jpl.nasa.gov/hysds-org/puppet-grq
  1. `factotum` - https://github.jpl.nasa.gov/hysds-org/puppet-factotum
  1. `ci` - https://github.jpl.nasa.gov/hysds-org/puppet-cont_int
- Generate a Github OAuth token: https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/ 

## Install HySDS framework on each instance
### Install HySDS framework on mozart
1. Log into your `mozart` instance and setup Github OAuth token file
   ```
   cd $HOME
   echo "GIT_OAUTH_TOKEN=<your github oauth token>" > .git_oauth_token
   chmod 400 .git_oauth_token
   ```
2. Clone the HySDS framework repostory and enter it
   ```
   git clone https://github.jpl.nasa.gov/hysds-org/hysds-framework.git
   cd hysds-framework
   ```
3. Select the HySDS framework release tag you'd like to install for mozart
   ```
   $ ./install.sh mozart
   HySDS install directory set to /home/ops/mozart
   New python executable in /home/ops/mozart/bin/python
   Installing Setuptools............................................done.
   Installing Pip...................................................done.
   Created virtualenv at /home/ops/mozart.
   [2017-08-09 19:25:37,789: INFO/main] Github repo URL: https://xxxxxxxx@github.jpl.nasa.gov/api/v3/repos/hysds-org/hysds-framework/releases
   [2017-08-09 19:25:37,798: INFO/_new_conn] Starting new HTTPS connection (1): github.jpl.nasa.gov
   No release specified. Use -r RELEASE | --release=RELEASE to install a specific release. Listing available releases:
   v2.0.0-alpha.1
   v2.0.0-alpha.2
   v2.0.0-alpha.3
   ```
4. Install the selected HySDS release (e.g. v2.0.0-alpha.3) for the mozart component
   ```
   $ ./install.sh mozart -r v2.0.0-alpha.3
   ```
### Install HySDS framework on metrics
1. Log into your `metrics` instance and setup Github OAuth token file
   ```
   cd $HOME
   echo "GIT_OAUTH_TOKEN=<your github oauth token>" > .git_oauth_token
   chmod 400 .git_oauth_token
   ```
2. Clone the HySDS framework repostory and enter it
   ```
   git clone https://github.jpl.nasa.gov/hysds-org/hysds-framework.git
   cd hysds-framework
   ```
3. Select the HySDS framework release tag you'd like to install for metrics
   ```
   $ ./install.sh metrics
   HySDS install directory set to /home/ops/metrics
   New python executable in /home/ops/metrics/bin/python
   Installing Setuptools............................................done.
   Installing Pip...................................................done.
   Created virtualenv at /home/ops/metrics.
   [2017-08-09 19:25:37,789: INFO/main] Github repo URL: https://xxxxxxxx@github.jpl.nasa.gov/api/v3/repos/hysds-org/hysds-framework/releases
   [2017-08-09 19:25:37,798: INFO/_new_conn] Starting new HTTPS connection (1): github.jpl.nasa.gov
   No release specified. Use -r RELEASE | --release=RELEASE to install a specific release. Listing available releases:
   v2.0.0-alpha.1
   v2.0.0-alpha.2
   v2.0.0-alpha.3
   ```
4. Install the selected HySDS release (e.g. v2.0.0-alpha.3) for the metrics component
   ```
   $ ./install.sh metrics -r v2.0.0-alpha.3
   ```
### Install HySDS framework on grq
1. Log into your `grq` instance and setup Github OAuth token file
   ```
   cd $HOME
   echo "GIT_OAUTH_TOKEN=<your github oauth token>" > .git_oauth_token
   chmod 400 .git_oauth_token
   ```
2. Clone the HySDS framework repostory and enter it
   ```
   git clone https://github.jpl.nasa.gov/hysds-org/hysds-framework.git
   cd hysds-framework
   ```
3. Select the HySDS framework release tag you'd like to install for grq
   ```
   $ ./install.sh grq
   HySDS install directory set to /home/ops/sciflo
   New python executable in /home/ops/sciflo/bin/python
   Installing Setuptools............................................done.
   Installing Pip...................................................done.
   Created virtualenv at /home/ops/sciflo.
   [2017-08-09 19:25:37,789: INFO/main] Github repo URL: https://xxxxxxxx@github.jpl.nasa.gov/api/v3/repos/hysds-org/hysds-framework/releases
   [2017-08-09 19:25:37,798: INFO/_new_conn] Starting new HTTPS connection (1): github.jpl.nasa.gov
   No release specified. Use -r RELEASE | --release=RELEASE to install a specific release. Listing available releases:
   v2.0.0-alpha.1
   v2.0.0-alpha.2
   v2.0.0-alpha.3
   ```
4. Install the selected HySDS release (e.g. v2.0.0-alpha.3) for the grq component
   ```
   $ ./install.sh grq -r v2.0.0-alpha.3
   ```
### Install HySDS framework on factotum (specialized verdi instance)
1. Log into your `factotum` instance and setup Github OAuth token file
   ```
   cd $HOME
   echo "GIT_OAUTH_TOKEN=<your github oauth token>" > .git_oauth_token
   chmod 400 .git_oauth_token
   ```
2. Clone the HySDS framework repostory and enter it
   ```
   git clone https://github.jpl.nasa.gov/hysds-org/hysds-framework.git
   cd hysds-framework
   ```
3. Select the HySDS framework release tag you'd like to install for factotum
   ```
   $ ./install.sh verdi
   HySDS install directory set to /home/ops/verdi
   New python executable in /home/ops/verdi/bin/python
   Installing Setuptools............................................done.
   Installing Pip...................................................done.
   Created virtualenv at /home/ops/verdi.
   [2017-08-09 19:25:37,789: INFO/main] Github repo URL: https://xxxxxxxx@github.jpl.nasa.gov/api/v3/repos/hysds-org/hysds-framework/releases
   [2017-08-09 19:25:37,798: INFO/_new_conn] Starting new HTTPS connection (1): github.jpl.nasa.gov
   No release specified. Use -r RELEASE | --release=RELEASE to install a specific release. Listing available releases:
   v2.0.0-alpha.1
   v2.0.0-alpha.2
   v2.0.0-alpha.3
   ```
4. Install the selected HySDS release (e.g. v2.0.0-alpha.3) for the factotum component
   ```
   $ ./install.sh verdi -r v2.0.0-alpha.3
   ```
### Install HySDS framework on ci (verdi specialized for continuous integration)
1. Log into your `ci` instance and setup Github OAuth token file
   ```
   cd $HOME
   echo "GIT_OAUTH_TOKEN=<your github oauth token>" > .git_oauth_token
   chmod 400 .git_oauth_token
   ```
2. Clone the HySDS framework repostory and enter it
   ```
   git clone https://github.jpl.nasa.gov/hysds-org/hysds-framework.git
   cd hysds-framework
   ```
3. Select the HySDS framework release tag you'd like to install for ci
   ```
   $ ./install.sh verdi
   HySDS install directory set to /home/ops/verdi
   New python executable in /home/ops/verdi/bin/python
   Installing Setuptools............................................done.
   Installing Pip...................................................done.
   Created virtualenv at /home/ops/verdi.
   [2017-08-09 19:25:37,789: INFO/main] Github repo URL: https://xxxxxxxx@github.jpl.nasa.gov/api/v3/repos/hysds-org/hysds-framework/releases
   [2017-08-09 19:25:37,798: INFO/_new_conn] Starting new HTTPS connection (1): github.jpl.nasa.gov
   No release specified. Use -r RELEASE | --release=RELEASE to install a specific release. Listing available releases:
   v2.0.0-alpha.1
   v2.0.0-alpha.2
   v2.0.0-alpha.3
   ```
4. Install the selected HySDS release (e.g. v2.0.0-alpha.3) for the ci component
   ```
   $ ./install.sh verdi -r v2.0.0-alpha.3
   ```
### Next Steps
Now that you have the HySDS framework installed on your cluster instances, continue on to **[[Cluster Setup]].**