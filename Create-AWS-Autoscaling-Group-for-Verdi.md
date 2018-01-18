# Setting up an AWS Autoscaling Group for Verdi (worker) fleet
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

In this tutorial, we create an Autoscaling Group (ASG) for our cluster to automatically scale out the number of worker instances based on a custom metric, i.e. JobsWaiting or JobsWaitingPerInstance. We assume that you have an AWS account, have familiarity with using the AWS dashboard and have configured your HySDS cluster in EC2.

1. Log into your AWS account and navigate to the EC2 service. On the left panel, click on the `AMIs` link. You should see the list of AMIs under your account. Look for your `verdi` AMI and note the AMI ID. 
2. Now click on `Auto Scaling Groups` in the left panel. Click on the `Create Auto Scaling group` button at the top. This will take you to a step-by-step wizard.
3. Select `Create a new launch configuration` and click on `Next Step`.
4. Click on the `My AMIs` tab on the left and paste in the AMI ID you noted in step 1 into the `Search my AMIs` text box. Press enter. Click on `Select` next to the AMI.
5. Select the instance type you would like to use for your workers and click on `Next: Configure details`.
6. Name the launch configuration, e.g. my-verdi-lc. Optionally, if you're going to use the spot market, click on `Request Spot Instances` and enter your maximum price. Finally click on the `Advanced Details` link to show the `User data` textarea. Ensure that `As text` is selected. Paste in the bundle url to your code bundle that was shipped out by mozart during the initial cluster setup. For example, if your code bundle was published to s3://death-valley-code-bucket/dumby-ops.tbz2, add the following to the textarea:
   ```
   BUNDLE_URL=s3://death-valley-code-bucket/dumby-ops.tbz2
   ```
   Then click on `Next: Add Storage`.
7. Select the security groups that the worker instances will use then click on `Review`.
   ```
8. Review all settings and click on `Create launch configuration`.
9. Select the key pair to use for the instances. You can either create a new one or select an existing key pair. Click on the acknowledgement and then `Crreate launch configuration`.
10. This create your launch configuration and automatically take you to the `Create Auto Scaling Group` wizard.
11. Name the group, e.g. my-verdi-ag, and set the group size to 0. Select the network to use and click on the `Subnet` text box to select all the subnets you want the ASG to create instances in. Click on `Next: Configure scaling policies`.
12. Add any notifications you may want and click on `Next: Configure Tags`.
13. Add any tags you may want the instances to have then click on `Review`.
14. Review the settings then click on `Create Auto Scaling group`.

### That's it!
Congratulations, you've created an ASG for your HySDS cluster. Next step is to add scaling policies to the ASG.
