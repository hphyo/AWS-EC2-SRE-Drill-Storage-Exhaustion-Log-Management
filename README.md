# AWS-EC2-SRE-Drill-Storage-Exhaustion-Log-Management
This repository documents a Site Reliability Engineering (SRE) drill focused on diagnosing and resolving application performance degradation on an AWS EC2 instance.

# Post-Mortem Executive Summary

Incident: The application's /health endpoint became unresponsive, returning an HTTP 503 (Unhealthy) error.

Root Cause: The application continuously generated unbounded logs, that exhausted the 10GB EC2 root volume (/dev/root) and brought disk usage to 100%

1. Immdiate Fix: To safetly free up disk space without crashing the application process, 

     sudo truncate -s 0 /var/log/storage-breaker/application.log 

command was used instead of rm to instantly clear the massive log file.

2. Long-Term Fix: Configured logrotate to manage the massive influx of logs and prevent future disk exhaustion.

Created a dedicated logrotate configuration: 
      sudo vi /etc/logrotate.d/storage-breaker

                    /var/log/storage-breaker/* {
                        su root root
                        size 100M
                        rotate 3
                        compress
                        missingok
                        notifempty
                        copytruncate
                    }
Implemented a logrotate policy to rotate the file when it reaches 100M, retain only the last 3 compressed (.gz) archives, and utilize copytruncate to ensure the application continues writing logs without interruption.

3. Cron Automation: Because the default daily rotation was too slow for the application's log generation rate, a custom cronjob (*/5 * * * *) was deployed to execute logrotate every 5 minutes.
      sudo crontab -e

      added the following rule:

      */5 * * * * /usr/sbin/logrotate /etc/logrotate.d/storage-breaker

4. Verification: 
        watch -n 60 ls -lah /var/log/storage-breaker/

5. Current Status: Resolved and stable. System logs are now being actively monitored, compressed, and rotated at 5-minute intervals, preventing future storage exhaustion.