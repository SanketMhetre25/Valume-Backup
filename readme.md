# AWS Volume Backup Automation Using Lambda

## Project Name

**AWS EBS Volume Backup Automation Using AWS Lambda**

---

# Project Introduction

This project automates the backup process of Amazon EC2 EBS volumes using AWS Lambda. The Lambda function creates EBS snapshots automatically and helps maintain data backups without manual intervention.

The solution uses AWS Lambda, IAM Roles, Amazon EC2, Amazon EBS Snapshots, and Amazon EventBridge Scheduler to create regular backups of attached EBS volumes.

This project reduces operational effort, improves backup consistency, and ensures data recovery capability in case of accidental data loss or system failure.

---

# Architecture Diagram

![alt text](img/AD.png)

---

# Tools Used

| Tool / Service  | Purpose                      |
| --------------- | ---------------------------- |
| AWS EC2         | Host application/server      |
| Amazon EBS      | Block storage volume         |
| AWS Lambda      | Serverless backup automation |
| IAM Role        | Permissions for Lambda       |
| EventBridge     | Scheduled execution          |
| CloudWatch Logs | Monitoring and logging       |
| Python (Boto3)  | Snapshot creation script     |

---

# Project Steps

## Step 1: Launch EC2 Instance

1. Login to AWS Management Console.
2. Navigate to EC2 Dashboard.
3. Launch a new EC2 instance.
4. Attach an EBS volume.
5. Verify the volume is available.
![alt text](img/EC2.png)

---

## Step 2: Create IAM Role

1. Open IAM Console.
2. Create a role for Lambda.
3. Attach the following permissions:

* AmazonEC2FullAccess
* CloudWatchLogsFullAccess

Or create a custom policy with permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshot",
        "ec2:DescribeVolumes",
        "ec2:CreateTags"
      ],
      "Resource": "*"
    }
  ]
}
```

4. Attach the role to Lambda.

![alt text](img/create-Role.png)

---

## Step 3: Create Lambda Function

1. Open Lambda Console.
2. Click Create Function.
3. Choose Author from Scratch.
4. Function Name:

```text
volume-backup
```

5. Runtime:

```text
Python 3.x
```

6. Select the IAM Role created earlier.
![alt text](img/create-LF.png)

---

## Step 4: Lambda Function Python Code

```python
import boto3
from datetime import datetime

ec2 = boto3.client('ec2')


```
![alt text](img/pythone-code.png)

---


## Step 5: Verify Snapshot Creation

1. Open EC2 Dashboard.
2. Navigate to:

```text
Elastic Block Store → Snapshots
```

3. Confirm that snapshots have been created.
4. Check snapshot tags and creation time.
![alt text](img/snapshot.png)

---

## Step 6: Configure EventBridge Scheduler

1. Open EventBridge Console.
2. Create Rule.
3. Select Schedule Pattern.

![alt text](img/configure.png)

---

## Step 7: Scheduled Backup Execution

EventBridge automatically triggers Lambda based on the configured schedule.

![alt text](img/sceduled-role.png)

---

# Project Summary

The AWS Volume Backup Automation project provides an automated solution for backing up EBS volumes using AWS Lambda and EventBridge Scheduler. The system eliminates manual backup tasks, ensures regular snapshot creation, improves disaster recovery readiness, and follows AWS serverless best practices. This solution is scalable, cost-effective, and suitable for production environments requiring automated backup management.

---

# Key Features

* Automated EBS Snapshot Creation
* Serverless Architecture
* Scheduled Daily Backups
* IAM-Based Secure Access
* CloudWatch Monitoring
* Cost-Effective Backup Solution
* Easy Disaster Recovery

---

# Author

**Sanket Mhetre**
Cloud & DevOps Engineer
Pune, Maharashtra, India

---