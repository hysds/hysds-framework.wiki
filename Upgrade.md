# Upgrade

For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

## Latest Releases
The latest releases are here: https://github.com/hysds/hysds-framework/releases.
Each was taken from the latest head state of all repos at time of release.

## Graceful Shutdown

To preserve the state of queued/running HySDS jobs `mozart`, the HySDS cluster should be brought down gracefully as follows:

### Turn off all timer based job submission scripts (e.g. crontab on `factotum`)

1. Log into into your `factotum` instance
   ```
   ssh -i <PEM file> ops@<factotum IP>
   ```
1. Back up your crontab and remove it to prevent jobs from being submitted during the upgrade process
   ```
   mkdir ~/crontabs
   crontab -l > crontab.$(date -u -Iseconds)
   crontab -r
   ```
1. Log into your `mozart` instance
   ```
   ssh -i <PEM file> ops@<mozart IP>
   ```
1. Shut down the syncer processes that updates job queue metrics (i.e. AWS CloudWatch) which triggers autoscaling of `verdi` workers:
   ```
   supervisorctl status  | grep ^sync_ | awk '{print $1}' | xargs -i -t supervisorctl stop {}
   ```
1. Cancel consumption of tasks:
   ```
   sudo rabbitmqctl list_queues 2>&1 | grep -v '^celery' | tail -n +2 | awk '{print $1}' | xargs -i -t celery -A hysds control cancel_consumer {}
   ```
1. Log into the RabbitMQ admin interface to ensure that all queues show `0` in the `Unacked` column of the `Queues` tab. To show only the job/tasks queues, enter `^(?!celery)` in the filter text box and check the `Regex` checkbox. If there are jobs/tasks currently running, you can either wait for them to complete or kill them manually. Below screenshot shows the `Unacked` column with all zeros signifying that there are no jobs/tasks currently running.
   [[https://github.com/hysds/hysds-framework/blob/master/wiki_images/upgrade-rabbitmq.png|alt=rabbitmq]]
1. Log into `figaro` and ensure that it matches what you see in the RabbitMQ admin interface
   [[https://github.com/hysds/hysds-framework/blob/master/wiki_images/upgrade-figaro.png|alt=head]]

## Upgrade

### Install HySDS framework on mozart

1. Log into your `mozart` instance
   ```
   ssh -i <PEM file> ops@<mozart IP>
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
