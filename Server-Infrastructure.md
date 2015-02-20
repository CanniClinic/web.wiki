#Server Infrastructure

We will be using AWS for our majority of all of our server infrastructure.

The utilization of a small EC2 instance will handle as our web server, application server, cache server, and database server. Over time we will look to break these out to their own instances. 

## EC2 Modules
* Ngnix - used to process all web requests.
* PHP-FPM - server side script processor.
* MySQL - used for data storage. 

## AWS Services
* IAM - User/Access Management
* VPC - Internal virtual private network (potential for future use)
* EC2 - Nginx, PHP-FPM, MySQL
* SES - Email Notifications
* SNS - Text/App Notifications
* S3 - Document storage
  * SSE/KMS - Server side encryption or Key Management Service
* CloudTrail - Monitor and log api transactions 

