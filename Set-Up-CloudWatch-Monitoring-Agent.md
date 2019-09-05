### 1. Create IAM roles for Cloudwatch Agent
   In the list of policies while creating IAM Role for EC2 instances, check CloudWatchAgentServerPolicy. Attach this role to PCM instances that need to use Cloudwatch Agent (e.g.Mozart).

### 2. Log into PCM instances (e.g.Mozart), download Cloudwatch Agent.

   ```wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm```

### 3. Install, configure, and start the Cloudwatch Agent. 
* These steps need admin privileges

_Install_

```sudo rpm -U ./amazon-cloudwatch-agent.rpm```

_Configure_

```sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard```

During configuration, you can select no on questions about collectd and StatD. They are third party libraries that need to be installed separately.

 ```
{
        "agent": {
                "metrics_collection_interval": 30,  
                "run_as_user": "cwagent" . 
        },
        "metrics": {
                "append_dimensions": {
                        "AutoScalingGroupName": "${aws:AutoScalingGroupName}",
                        "ImageId": "${aws:ImageId}",
                        "InstanceId": "${aws:InstanceId}",
                        "InstanceType": "${aws:InstanceType}"
                },
                "metrics_collected": {
                        "cpu": {
                                "measurement": [
                                        "cpu_usage_idle",
                                        "cpu_usage_iowait",
                                        "cpu_usage_user",
                                        "cpu_usage_system"
                                ],
                                "metrics_collection_interval": 30,
                                "resources": [
                                        "*"
                                ],
                                "totalcpu": false
                        },
                        "disk": {
                                "measurement": [
                                        "used_percent",
                                        "inodes_free"
                                ],
                                "metrics_collection_interval": 30,
                                "resources": [
                                        "*"
                                ]
                        },
                        "diskio": {
                                "measurement": [
                                        "io_time",
                                        "write_bytes",
                                        "read_bytes",
                                        "writes",
                                        "reads"
                                ],
                                "metrics_collection_interval": 30,
                                "resources": [
                                        "*"
                                ]
                        },
                        "diskio": {
                                "measurement": [
                                        "io_time",
                                        "write_bytes",
                                        "read_bytes",
                                        "writes",
                                        "reads"
                                ],
                                "metrics_collection_interval": 30,
                                "resources": [
                                        "*"
                                ]
                        },
                        "mem": {
                                "measurement": [
                                        "mem_used_percent"
                                ],
                                "metrics_collection_interval": 30
                        },
                        "netstat": {
                                "measurement": [
                                        "tcp_established",
                                        "tcp_time_wait"
                                ],
                                "metrics_collection_interval": 30
                        },
                        "statsd": {
                                "metrics_aggregation_interval": 30,
                                "metrics_collection_interval": 10,
                                "service_address": ":8125"
                        },
                        "swap": {
                                "measurement": [
                                        "swap_used_percent"
                                ],
                                "metrics_collection_interval": 30
                        }
                }
        }
  }
```
_Start_
                                                                                                                                    
```sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s```
* Navigate to Cloudwatch Management Console, on the left navigation pane select Metrics. You should see CWAgent under Custom Namespaces with two metrics available, swap_used_percent and mem_used_percent. Sysadmin can add additional metrics by manually editing config.json. For example, see https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html
* Create Alarms for testing threshold usage. For Cloudwatch Agent, there are only two metrics.  During the alarm creation process, you need to create or select an SNS topics to send the alarm to.
* In the Cloudwatch Dashboard, create or select a dashboard and add a widget for the metrics to monitor.

