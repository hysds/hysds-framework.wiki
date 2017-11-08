# Initial Cluster Setup
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

When installation of the HySDS framework is complete on each of the cluster instances (see [[Installation]]), we must configure them so that they can talk to each other. We do this using the `hysds_cluster_setup` repo on the `mozart` instance. The idea is that all code and configuration is centralized on the `mozart` instance and when ready to deploy updates during the development cycle or when upgrading operations, we can push them easily from a single location.

1. Setup the `hysds_cluster_setup` repo on `mozart`.
   ### Option 1 (recommended)
   A copy of the `hysds_cluster_setup` repo was installed on you `mozart` instance during [[Installation]]. Copy it to the home directory of your ops user:
   ```
   cd $HOME
   cp -rp mozart/ops/hysds_cluster_setup* hysds_cluster_setup
   cd hysds_cluster_setup
   ```
   ### Option 2 (for developers)
   You can instead navigate to the `hysds_cluster_setup` repo at https://github.com/hysds/hysds_cluster_setup and click "Fork" at the top right. Once you've created a fork of the repo, log into your `mozart` instance and clone your forked repo
   ```
   cd $HOME
   git clone https://github.com/pymonger/hysds_cluster_setup.git
   cd hysds_cluster_setup
   ```
   Add an upstream remote so that you can pull in future updates from https://github.com/hysds/hysds_cluster_setup
   ```
   git remote add upstream https://github.com/hysds/hysds_cluster_setup.git
   git fetch upstream
   ```
   and create a branch from master for your HySDS cluster
   ```
   git checkout master
   git checkout -b test-cluster
   ```
2. Copy the `cluster.py.example` file to `cluster.py`
   ```
   cp cluster.py.example cluster.py
   ```
3. Copy the `context.sh.example` file to `context.sh` and secure permissions
   ```
   cp context.sh.example context.sh
   chmod 700 context.sh
   ```
4. Edit the `context.sh` file and update the fields for your cluster. A description of the fields with examples below

   | field | description | example |
   | ----- | ----------- | ------- |
   | MOZART_PVT_IP | private IP address of `mozart` instance | 100.64.134.201 |
   | MOZART_PUB_IP | publicly accessible IP address of `mozart` instance, e.g. Elastic IP; can be the same as MOZART_PVT_IP | 64.34.21.123 |
   | MOZART_FQDN | publicly resolvable FQDN of `mozart` instance; can be the same as MOZART_PVT_IP | gman-jobs.hysds.net |
   | MOZART_RABBIT_PVT_IP | private IP address of `mozart` rabbitMQ instance (if running rabbitMQ on a different instance); otherwise replicate value from MOZART_PVT_IP | 100.64.134.201 |
   | MOZART_RABBIT_PUB_IP | publicly accessible IP address of `mozart` rabbitMQ instance (if running rabbitMQ on a different instance); otherwise replicate value from MOZART_PUB_IP | 64.34.21.123 |
   | MOZART_RABBIT_FQDN | publicly resolvable FQDN of `mozart` rabbitMQ instance (if running rabbitMQ on a different instance); otherwise replicate value from MOZART_FQDN | gman-jobs.hysds.net |
   | MOZART_RABBIT_USER | rabbitMQ user account; default installed by rabbitMQ is `guest` | guest |
   | MOZART_RABBIT_PASSWORD | rabbitMQ user password; default installed by rabbitMQ is `guest` | guest |
   | MOZART_REDIS_PVT_IP | private IP address of `mozart` redis instance (if running redis on a different instance); otherwise replicate value from MOZART_PVT_IP | 100.64.134.201 |
   | MOZART_REDIS_PUB_IP | publicly accessible IP address of `mozart` redis instance (if running redis on a different instance); otherwise replicate value from MOZART_PUB_IP | 64.34.21.123 |
   | MOZART_REDIS_FQDN | publicly resolvable FQDN of `mozart` redis instance (if running redis on a different instance); otherwise replicate value from MOZART_FQDN | gman-jobs.hysds.net |
   | MOZART_ES_PVT_IP | private IP address of `mozart` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from MOZART_PVT_IP | 100.64.134.201 |
   | MOZART_ES_PUB_IP | publicly accessible IP address of `mozart` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from MOZART_PUB_IP | 64.34.21.123 |
   | MOZART_ES_FQDN | publicly resolvable FQDN of `mozart` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from MOZART_FQDN | gman-jobs.hysds.net |
   | OPS_USER | ops account on HySDS cluster instances | ops or hysdsops or swotops |
   | OPS_HOME | ops account home directory on HySDS cluster instances | /home/ops or /data/home/hysdsops |
   | OPS_PASSWORD_HASH | sha224sum password hash for ops user account login to HySDS web interfaces | output of `echo -n mypassword \| sha224sum` |
   | LDAP_GROUPS | comma-separated list of LDAP groups to use for user authentication into HySDS web interfaces | hysds-v2,aria.users,ariamh |
   | KEY_FILENAME | private ssh key to use for logging into other cluster instances; used for deployment via fabric | /home/ops/.ssh/id_rsa |
   | JENKINS_USER | account on `ci` instance that owns and runs the Jenkins CI server | jenkins |
   | JENKINS_DIR | location of the Jenkins HOME directory (where jobs/ directory is located) | /var/lib/jenkins |
   | METRICS_PVT_IP | private IP address of `metrics` instance | 100.64.134.153 |
   | METRICS_PUB_IP | publicly accessible IP address of `metrics` instance, e.g. Elastic IP; can be the same as METRICS_PVT_IP | 64.34.21.124 |
   | METRICS_FQDN | publicly resolvable FQDN of `metrics` instance; can be the same as METRICS_PVT_IP | gman-metrics.hysds.net |
   | METRICS_REDIS_PVT_IP | private IP address of `metrics` redis instance (if running redis on a different instance); otherwise replicate value from METRICS_PVT_IP | 100.64.134.153 |
   | METRICS_REDIS_PUB_IP | publicly accessible IP address of `metrics` redis instance (if running redis on a different instance); otherwise replicate value from METRICS_PUB_IP | 64.34.21.123 |
   | METRICS_REDIS_FQDN | publicly resolvable FQDN of `metrics` redis instance (if running redis on a different instance); otherwise replicate value from METRICS_FQDN | gman-metrics.hysds.net |
   | METRICS_ES_PVT_IP | private IP address of `metrics` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from METRICS_PVT_IP | 100.64.134.153 |
   | METRICS_ES_PUB_IP | publicly accessible IP address of `metrics` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from METRICS_PUB_IP | 64.34.21.124 |
   | METRICS_ES_FQDN | publicly resolvable FQDN of `metrics` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from METRICS_FQDN | gman-metrics.hysds.net |
   | GRQ_PVT_IP | private IP address of `grq` instance | 100.64.134.71 |
   | GRQ_PUB_IP | publicly accessible IP address of `grq` instance, e.g. Elastic IP; can be the same as GRQ_PVT_IP | 64.34.21.125 |
   | GRQ_FQDN | publicly resolvable FQDN of `grq` instance; can be the same as GRQ_PVT_IP | gman-grq.hysds.net |
   | GRQ_PORT | port to use for the grq2 REST API | 8878 |
   | GRQ_ES_PVT_IP | private IP address of `grq` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from GRQ_PVT_IP | 100.64.134.71 |
   | GRQ_ES_PUB_IP | publicly accessible IP address of `grq` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from GRQ_PUB_IP | 64.34.21.125 |
   | GRQ_ES_FQDN | publicly resolvable FQDN of `grq` elasticsearch instance (if running elasticsearch on a different instance); otherwise replicate value from GRQ_FQDN | gman-grq.hysds.net |
   | FACTOTUM_PVT_IP | private IP address of `factotum` instance | 100.64.134.184 |
   | FACTOTUM_PUB_IP | publicly accessible IP address of `factotum` instance, e.g. Elastic IP; can be the same as FACTOTUM_PVT_IP | 64.34.21.126 |
   | FACTOTUM_FQDN | publicly resolvable FQDN of `factotum` instance; can be the same as FACTOTUM_PVT_IP | gman-factotum.hysds.net |
   | CI_PVT_IP | private IP address of `ci` instance | 100.64.134.179 |
   | CI_PUB_IP | publicly accessible IP address of `ci` instance, e.g. Elastic IP; can be the same as CI_PVT_IP | 64.34.21.127 |
   | CI_FQDN | publicly resolvable FQDN of `ci` instance; can be the same as CI_PVT_IP | gman-ci.hysds.net |
   | VERDI_PVT_IP | private IP address of `verdi` instance; if no `verdi` instance, use `ci` instance value for CI_PVT_IP | 100.64.134.179 |
   | VERDI_PUB_IP | publicly accessible IP address of `verdi` instance, e.g. Elastic IP; if no `verdi` instance, use `ci` instance value for CI_PUB_IP | 64.34.21.127 |
   | VERDI_FQDN | publicly resolvable FQDN of `verdi` instance; if no `verdi` instance, use `ci` instance value for CI_FQDN | gman-ci.hysds.net |
   | JENKINS_API_USER | Jenkins user account to use for access to Jenkins API | gmanipon |
   | JENKINS_API_KEY | Jenkins user API key to use for access to Jenkins API. Go to an already set up Jenkins web page and click on “People”, your username, then “Configure”. Click on “Show API Token”. Use that token and you username for API_USER. | \<api key\> |
   | DAV_SERVER | WebDAV server for dataset publication (optional); leave blank if using S3 | aria-dav.jpl.nasa.gov |
   | DAV_USER | WebDAV server account with R/W access | ops |
   | DAV_PASSWORD | DAV_USER account password | \<password\> |
   | DATASET_AWS_ACCESS_KEY | AWS access key for account or role with R/W access to S3 bucket for dataset repository | \<access key\> |
   | DATASET_AWS_SECRET_KEY | AWS secret key for DATASET_AWS_ACCESS_KEY | \<secret key\> |
   | DATASET_AWS_REGION | AWS region for S3 bucket for dataset repository | us-west-2 |
   | DATASET_S3_ENDPOINT | S3 endpoint for the DATASET_AWS_REGION | s3-us-west-2.amazonaws.com |
   | DATASET_S3_WEBSITE_ENDPOINT | S3 website endpoint for the DATASET_AWS_REGION | s3-website-us-west-2.amazonaws.com |
   | DATASET_BUCKET | bucket name for dataset repository | ops-product-bucket |
   | AWS_ACCESS_KEY | AWS access key for account or role with R/W access to S3 bucket for code/config bundle and docker image repository; can be the same as DATASET_AWS_ACCESS_KEY | \<access key\> |
   | AWS_SECRET_KEY | AWS secret key for AWS_ACCESS_KEY; can be the same as DATASET_AWS_SECRET_KEY | \<secret key\> |
   | AWS_REGION | AWS region for S3 bucket for code/config bundle and docker image repository | us-west-2 |
   | S3_ENDPOINT | S3 endpoint for the AWS_REGION | s3-us-west-2.amazonaws.com |
   | CODE_BUCKET | bucket name for code/config bundle and docker image repository | ops-code-bucket |
   | VERDI_PRIMER_IMAGE | S3 url to `verdi` docker image in CODE_BUCKET | s3://ops-code-bucket/hysds-verdi-20170824.tar.gz |
   | VERDI_TAG | docker tag for `verdi` docker image | 20170824 |
   | VERDI_UID | UID of ops user on `ci` instance; used to sync UID upon docker image creation | 1001 |
   | VERDI_GID | GID of ops user on `ci` instance; used to sync GID upon docker image creation | 1001 |
   | AUTOSCALE_WORKER_NAME | tag value to use for autoscaling workers; currently not used | ops-autoscale-verdi-worker |
   | PROJECTS | space-delimited list of projects to create code bundles for | "dumby dumby_urgent" |
   | MONITORED_QUEUE | name of HySDS worker queue to monitor using CloudWatch custom metrics (for triggering of AutoScale groups | dumby-job_worker-large |
   | PROVES_URL | url to PROV-ES server (optional) | https://prov-es.jpl.nasa.gov/beta |
   | PROVES_IMPORT_URL | PROV-ES API url for import of PROV-ES documents (optional) | https://prov-es.jpl.nasa.gov/beta/api/v0.1/prov_es/import/json |
   | DATASETS_CFG | location of [datasets configuration](https://github.com/hysds/hysds-framework/wiki/Datasets#dataset-configuration-how-to-configure-hysds-to-recognize-a-dataset-for-ingest) on workers | /home/ops/verdi/etc/datasets.json |
   | SYSTEM_JOBS_QUEUE | name of queue to use for system jobs | system-jobs-queue |
   | GIT_OAUTH_TOKEN | Github OAuth token to use on `ci` instance when checking out code for continuous integration | \<token\> |
5. Copy the datasets.json.s3 template to datasets.json
   ```
   cp files/datasets.json.s3 files/datasets.json
   ```
6. Create ssh private/public keys for automating deployment and append the contents of the public key generated to ~/.ssh/authorized_keys
   ```
   ssh-keygen -t rsa
   cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
   ```
7. To allow Fabric to log into other instances to make updates, other instances needs this key. Log into the rest of the instances (`metrics`, `grq`, `factotum`, and `ci`) and append the contents of the public key generated to each instance's ~/.ssh/authorized_keys with the key for user hysdsops @ mozart.
8. Update code in environment, updates aws credentials from env var, etc. On the `mozart` instance, run the `update_mozart.sh` script
    ```
    ./update_mozart.sh
    ```
    You can ignore errors like
    ```
    [172.31.4.210] Executing task 'mozartd_stop'
    [172.31.4.210] run: kill -TERM `cat mozart/run/supervisord.pid`
    [172.31.4.210] out: cat: mozart/run/supervisord.pid: No such file or directory
    [172.31.4.210] out: kill: usage: kill [-s sigspec | -n signum | -sigspec] pid | jobspec ... or kill -l [sigspec]
    [172.31.4.210] out: 

    Warning: run() received nonzero return code 1 while executing 'kill -TERM `cat mozart/run/supervisord.pid`'!
    ```
    since `supervisord` is not running. Other than that, you'll need to fix those errors before proceeding. See [hysds_cluster_setup FAQs](FAQs#hysds_cluster_setup). After a successful run of the `update_mozart.sh` script, the `mozart` instance is ready to run its HySDS services.
12. [Create 2 buckets](http://docs.aws.amazon.com/AmazonS3/latest/gsg/CreatingABucket.html): one for your code and docker images (e.g. death-valley-code-bucket) and another for your datasets repository (e.g. death-valley-product-bucket). Once they've been created, check that `mozart` was provisioned with proper AWS credentials
    ```
    pip install -U awscli
    aws s3 ls
    ```
    should provide a listing of buckets in your AWS account, e.g.
    ```
    2017-08-25 19:06:25 death-valley-code-bucket
    2017-08-25 19:04:13 death-valley-product-bucket
    ```
    If you receive any errors, they will need to be addressed.
9. Update the rest of the HySDS instances
    ```
    ./update_metrics.sh
    ./update_grq.sh
    ./update_factotum.sh
    ./update_verdi.sh
    ```
    You'll need to fix any errors before proceeding. See [hysds_cluster_setup FAQs](FAQs#hysds_cluster_setup). After a successful run of each script, each instance is ready to run its respective HySDS services.
    At this point, you've vetted the update process for each HySDS instance and so for future updates, you can call `update.sh` instead to run the update scripts for all of the instances whenever you want to push code or configuration updates
    ```
    ./update.sh
    ```
10. Run the shipper script, `ship_verdi_code_bundle.sh`, to generate the code/configuration deployment bundles (aka code bundles) for each `PROJECT` and have them uploaded to your `CODE_BUCKET` bucket in S3. Recall that you defined your `PROJECTS` and `CODE_BUCKET` in the `context.sh` and we assume you've already created the bucket. The code/configuration bundle is what `verdi` instances pull upon bootup to configure themselves for your HySDS cluster
    ```
    ./ship_verdi_code_bundle.sh
    ```
11. At this point our HySDS instances have been updated and the code bundles published to S3. We can now start up each instance one-by-one in the cluster and check that the HySDS services start up fine. Starting with `mozart`
    ```
    ./start_mozart.sh
    ```
    then check for the status of its services
    ```
    fab -f cluster.py -R mozart status
    ```
    which dumps the `supervisord` status
    ```
    [172.31.4.210] Executing task 'status'
    [172.31.4.210] run: supervisorctl status
    [172.31.4.210] out: figaro                                           RUNNING   pid 27297, uptime 0:14:27
    [172.31.4.210] out: flower                                           RUNNING   pid 27290, uptime 0:14:27
    [172.31.4.210] out: instance_stats                                   RUNNING   pid 27295, uptime 0:14:27
    [172.31.4.210] out: logstash_indexer                                 RUNNING   pid 27298, uptime 0:14:27
    [172.31.4.210] out: mozart_job_management                            RUNNING   pid 27291, uptime 0:14:27
    [172.31.4.210] out: orchestrator_datasets:orchestrator_datasets-00   RUNNING   pid 27296, uptime 0:14:27
    [172.31.4.210] out: orchestrator_jobs:orchestrator_jobs-00           RUNNING   pid 27300, uptime 0:14:27
    [172.31.4.210] out: process_events                                   RUNNING   pid 27302, uptime 0:14:27
    [172.31.4.210] out: sync_ec2_job_metric-dumby-job_worker-large       RUNNING   pid 27292, uptime 0:14:27
    [172.31.4.210] out: watchdog_job_timeouts                            RUNNING   pid 27299, uptime 0:14:27
    [172.31.4.210] out: watchdog_task_timeouts                           RUNNING   pid 27293, uptime 0:14:27
    [172.31.4.210] out: watchdog_worker_timeouts                         RUNNING   pid 27294, uptime 0:14:27
    [172.31.4.210] out: 


    Done.
    ```
    All services should show as `RUNNING`. If there are services that fail to start up to a `RUNNING` state, you'll need to fix them before proceeding. See [supervisord FAQs](FAQs#supervisord).
12. Next start up `metrics`
    ```
    ./start_metrics.sh
    ```
    then check for the status of its services
    ```
    fab -f cluster.py -R metrics status
    ```
    which dumps the `supervisord` status
    ```
    [172.31.4.66] Executing task 'status'
    [172.31.4.66] run: supervisorctl status
    [172.31.4.66] out: elasticsearch-head               RUNNING   pid 9070, uptime 0:01:33
    [172.31.4.66] out: instance_stats                   RUNNING   pid 9069, uptime 0:01:33
    [172.31.4.66] out: kibana                           RUNNING   pid 9073, uptime 0:01:33
    [172.31.4.66] out: logstash_indexer                 RUNNING   pid 9068, uptime 0:01:33
    [172.31.4.66] out: 


    Done.
    ```
    All services should show as `RUNNING`. If there are services that fail to start up to a `RUNNING` state, you'll need to fix them before proceeding. See [supervisord FAQs](FAQs#supervisord).
13. Next start up `grq`
    ```
    ./start_grq.sh
    ```
    then check for the status of its services
    ```
    fab -f cluster.py -R grq status
    ```
    which dumps the `supervisord` status
    ```
    [172.31.2.41] Executing task 'status'
    [172.31.2.41] run: supervisorctl status
    [172.31.2.41] out: grq2                             RUNNING   pid 8285, uptime 0:00:45
    [172.31.2.41] out: tosca                            RUNNING   pid 8286, uptime 0:00:45
    [172.31.2.41] out: 


    Done.
    ```
    All services should show as `RUNNING`. If there are services that fail to start up to a `RUNNING` state, you'll need to fix them before proceeding. See [supervisord FAQs](FAQs#supervisord).
14. Next start up `factotum`
    ```
    ./start_factotum.sh
    ```
    then check for the status of its services
    ```
    fab -f cluster.py -R factotum status
    ```
    which dumps the `supervisord` status
    ```
    [172.31.6.173] Executing task 'status'
    [172.31.6.173] run: supervisorctl status
    [172.31.6.173] out: import_prov_es:import_prov_es-00           RUNNING   pid 9363, uptime 0:00:24
    [172.31.6.173] out: instance_stats                             RUNNING   pid 9368, uptime 0:00:24
    [172.31.6.173] out: tsunamid                                   RUNNING   pid 9369, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-00   RUNNING   pid 9398, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-01   RUNNING   pid 9399, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-02   RUNNING   pid 9400, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-03   RUNNING   pid 9401, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-04   RUNNING   pid 9394, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-05   RUNNING   pid 9395, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-06   RUNNING   pid 9396, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-07   RUNNING   pid 9397, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-08   RUNNING   pid 9390, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-09   RUNNING   pid 9391, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-10   RUNNING   pid 9376, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-11   RUNNING   pid 9375, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-12   RUNNING   pid 9374, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-13   RUNNING   pid 9373, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-14   RUNNING   pid 9380, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-15   RUNNING   pid 9379, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-16   RUNNING   pid 9378, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-17   RUNNING   pid 9377, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-18   RUNNING   pid 9383, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-19   RUNNING   pid 9382, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-20   RUNNING   pid 9392, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-21   RUNNING   pid 9393, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-22   RUNNING   pid 9381, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-23   RUNNING   pid 9384, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-24   RUNNING   pid 9388, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-25   RUNNING   pid 9389, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-26   RUNNING   pid 9386, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-27   RUNNING   pid 9387, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-28   RUNNING   pid 9371, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-29   RUNNING   pid 9372, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-30   RUNNING   pid 9385, uptime 0:00:24
    [172.31.6.173] out: user_rules_dataset:user_rules_dataset-31   RUNNING   pid 9370, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-00           RUNNING   pid 9415, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-01           RUNNING   pid 9414, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-02           RUNNING   pid 9413, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-03           RUNNING   pid 9412, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-04           RUNNING   pid 9419, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-05           RUNNING   pid 9418, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-06           RUNNING   pid 9417, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-07           RUNNING   pid 9416, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-08           RUNNING   pid 9421, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-09           RUNNING   pid 9420, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-10           RUNNING   pid 9428, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-11           RUNNING   pid 9429, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-12           RUNNING   pid 9430, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-13           RUNNING   pid 9431, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-14           RUNNING   pid 9424, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-15           RUNNING   pid 9425, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-16           RUNNING   pid 9426, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-17           RUNNING   pid 9427, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-18           RUNNING   pid 9432, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-19           RUNNING   pid 9433, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-20           RUNNING   pid 9409, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-21           RUNNING   pid 9408, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-22           RUNNING   pid 9411, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-23           RUNNING   pid 9410, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-24           RUNNING   pid 9405, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-25           RUNNING   pid 9404, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-26           RUNNING   pid 9407, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-27           RUNNING   pid 9406, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-28           RUNNING   pid 9403, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-29           RUNNING   pid 9402, uptime 0:00:24
    [172.31.6.173] out: user_rules_job:user_rules_job-30           RUNNING   pid 9422, uptime 0:00:23
    [172.31.6.173] out: user_rules_job:user_rules_job-31           RUNNING   pid 9423, uptime 0:00:23
    [172.31.6.173] out: user_rules_trigger:user_rules_trigger-00   RUNNING   pid 9364, uptime 0:00:24
    [172.31.6.173] out: user_rules_trigger:user_rules_trigger-01   RUNNING   pid 9365, uptime 0:00:24
    [172.31.6.173] out: user_rules_trigger:user_rules_trigger-02   RUNNING   pid 9366, uptime 0:00:24
    [172.31.6.173] out: user_rules_trigger:user_rules_trigger-03   RUNNING   pid 9367, uptime 0:00:24
    [172.31.6.173] out: 
    
    
    Done.
    ```
    All services should show as `RUNNING`. If there are services that fail to start up to a `RUNNING` state, you'll need to fix them before proceeding. See [supervisord FAQs](FAQs#supervisord).
15. At this point, you've vetted the startup process for each HySDS instance and so for future updates, you can call `start.sh` instead of the individual `start_*.sh` scripts to startup the HySDS services on all of the instances
    ```
    ./start.sh
    ```
    Similarly, the `reset.sh` script runs the `reset_*.sh` scripts to clear out jobs and queues before starting up the HySDS services on each instance
    ```
    ./reset.sh
    ```
    To stop the cluster instances, run `stop.sh`
    ```
    ./stop.sh
    ```
    which runs the `stop_*.sh` scripts effectively sending a SIGTERM to the `supervisord` process on each instance which then propagates down to each individual service.

### Next Steps
Now that you have your HySDS cluster configured, continue on to **[[Hello World]].**