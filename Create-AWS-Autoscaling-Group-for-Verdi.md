# Setting up an AWS Autoscaling Group for Verdi (worker) fleet
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

In this tutorial, we use the `sdscli` to create Autoscaling Group (ASG) for our cluster to automatically scale out the number of worker instances based on a custom target tracking metric, i.e. JobsWaitingPerInstance. We assume that you have an AWS account, have configured your HySDS cluster in EC2 and have completed cluster setup per **[[Cluster Setup]]**.

1. Log into `mozart` instance and source the mozart virtual environment:
   ```
   source ~/mozart/bin/activate
   ```
1. Run `sdscli` command to create cloud autoscaling groups for your cluster:
   ```
   sds cloud asg create   
   ```

   The command will prompt you for information needed to create the launch configurations and autoscaling groups:
   ```
   Current verdi AMIs are:
   
   0. SWOT PCM VERDI 2017-09-26 - ami-12345678 (2017-09-26T20:28:48.000Z)
   1. CentOS 7 SWOT Verdi 2017-10-04 - ami-12345679 (2017-10-04T03:23:59.000Z)
   2. CentOS 7 SWOT Verdi 2017-12-11 - ami-12345677 (2017-12-11T22:56:59.000Z)
   3. CentOS 7 SWOT Verdi 2017-12-15 - ami-12345676 (2017-12-15T01:51:23.000Z)
   4. CentOS 7 SWOT Verdi 2018-02-14 - ami-12345675 (2018-02-14T19:28:26.000Z)
   
   Select verdi AMI to use for launch configurations: 4
   Current key pairs are:
   
   0. gman-test
   1. gman
   2. pcmdev
   
   Select key pair to use for launch configurations: 0
   Current security groups are:
   
   0. vpc-12345678 - PCM Factotum and CI - sg-12345678
   1. vpc-12345678 - default - sg-12345679
   2. vpc-12345678 - Verdi - sg-12345670
   
   Select security groups to use for launch configurations (space between each selected): 1 2
   ########################################
   Configuring autoscaling group:
   gman-swot-asg-r1-swot-dev
   ########################################
   Refer to https://www.ec2instances.info/ and enter instance type to use for launch configuration: c3.xlarge
   Do you want to use spot instances [y/n]: y
   Enter spot price bid: 0.21
   Created launch configuration gman-swot-asg-r1-swot-dev-c3.xlarge-spot-0.21-launch-config.
   Created autoscaling group gman-swot-asg-r1-swot-dev
   Added target tracking scaling policy gman-swot-asg-r1-swot-dev-large-target-tracking to gman-swot-asg-r1-swot-dev
   Added target tracking scaling policy gman-swot-asg-r1-swot-dev-small-target-tracking to gman-swot-asg-r1-swot-dev
   ########################################
   Configuring autoscaling group:
   gman-swot-asg-r1-swot_urgent-dev
   ########################################
   Refer to https://www.ec2instances.info/ and enter instance type to use for launch configuration: c3.xlarge
   Do you want to use spot instances [y/n]: y
   Enter spot price bid: 0.21
   Created launch configuration gman-swot-asg-r1-swot_urgent-dev-c3.xlarge-spot-0.21-launch-config.
   Created autoscaling group gman-swot-asg-r1-swot_urgent-dev
   Added target tracking scaling policy gman-swot-asg-r1-swot_urgent-dev-large-target-tracking to gman-swot-asg-r1-swot_urgent-dev
   Added target tracking scaling policy gman-swot-asg-r1-swot_urgent-dev-small-target-tracking to gman-swot-asg-r1-swot_urgent-dev
   ```
1. Navigate to your AWS dashboard and check that the Autoscaling groups and launch configurations were created fine:

   [[https://github.com/hysds/hysds-framework/blob/master/wiki_images/sdscli-autoscaling_groups.png|alt=autoscaling]]

   [[https://github.com/hysds/hysds-framework/blob/master/wiki_images/sdscli-launch_configs.png|alt=launch_configs]]

1. Note that the min/max/desired values for the Autoscaling groups are set to 0 by default. Modify them accordingly to allow scale up.
   

### That's it!
Congratulations, you've created an ASG for your HySDS cluster. Next step is to add scaling policies to the ASG.
