Introduction

Present Watchdog Notifications
watchdog slackbot notifications are sent to slack jpl team - #hysds-notification for the following conditions:
o	(1) processing is alive: monitor for job types that have not successfully completed in timeout period
o	 (2) processing job timeouts: monitor for job-started and job-offline timeouts
	TODO: check for stale job-start and job-offline , and send notification to slackbot notification
•	For each (job-start + job-offline) jobs
o	Look up that job’s soft time limit
o	Check if (time started + soft time limit + margin) > now. That is if the time limit with some margin (e.g. 5-mins) has elapsed. If it has, the job should have been killed by celery/verdi by now.
o	But if not, the job as shown in Mozart will be stale and stuck in job-started state. Send notifications for these.
o	
o	(3) processing task timeouts: monitor for celery task-started timeouts
o	TODO: Similar to checking for stale job-started timeouts
o	(4) worker is alive: monitor for worker-heartbeat timeouts
	TODO: Change to emit slackbot notification instead of tagging resource=worker in ES
o	(5) queue churn: monitor for if have active workers draining each queue
	Checks if workers exists that drain each non-empty queue
•	Documentation
o	currently at https://wiki.jpl.nasa.gov/display/hysds/Watchdog+Resource+Checks

