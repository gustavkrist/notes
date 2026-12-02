---
id: "Auto Scaling & Monitoring"
aliases: []
tags: []
---

## Elastic Load Balancing

Distribute incoming application/network traffic across multiple targets in single AZ or multiple AZs

![[Pasted image 20261126004846.png]]

- Three types:
  - Application load balancer - OSI layer 7, HTTP/HTTPS traffic
  - Network load balancer - OSI layer 4, TCP/UDP/TLS traffic
  - Classic load balancer - HTTP(S), TCP, SSL to EC2 instances
- For application and network LB: register targets in target groups, route traffic to the target groups
- For classic LB: register instances with the load balancer

![[Pasted image 20261126005141.png]]

### Use cases

- Highly available and fault-tolerant applications
- Containerized applications
- Elasticity and scalability
- VPC
- Hybrid environment
- Invoke lambda functions over HTTP(S)

### Load Balancer Monitoring

- Amazon CloudWatch metrics
  - Used to verify system is performing as expected
  - Creates alarm to initiate action if metric goes outside acceptable range
- Access logs
  - Capture detailed information about requests sent to LB
- AWS CloudTrail logs
  - Capture who, what, when, and where of API interactions in AWS services

## AWS CloudWatch

- Monitors
  - AWS resources
  - Applications running on AWS
- Collects and tracks
  - Standard metrics
  - Custom metrics
- Alarms
  - Send notifications to Amazon SNS topic
  - Perform Amazon EC2 auto scaling or EC2 actions
- Events
  - Define rules to match changes in AWS environment and route events to one or more target functions or streams

### Alarms

- Can be based on
  - Static threshold
  - Anomaly detection
  - Metric math expression
- Specify
  - Namespace
  - Metric
  - Statistic
  - Period
  - Conditions
  - Additional configuration
  - Actions

![[Pasted image 20261126005819.png]]

## EC2 Auto Scaling

![[Pasted image 20261126005937.png]]

- Scaling necessary to fluctuate capacity based on required compute
- Helps maintain application availability
- Can automatically add/remove EC2 instances according to user-defined conditions
- Detects unhealthy instances and replaces automatically
- Several scaling options:
  - Manual
  - Scheduled
  - Dynamic
  - On-demand
  - Predictive

### Auto Scaling Group

![[Pasted image 20261126010201.png]]

- Collection of EC2 instances that are treated as a logical grouping for purposes of automatic scaling and management
- Launch instances = **Scale out**
- Terminate instances = **Scale in**
- ASG uses launch configuration:
  - AMI
  - Instance type
  - IAM role
  - Security groups
  - EBS volumes
- Choose VPC and subnets to deploy into
- Attach load balancer to monitor when to deploy

#### When (to scale)

- Maintain current number - health checks
- Manual scaling - min, max, desired capacity
- Scheduled scaling - Scheduled actions
  - When you know exactly when to increase/decrease capacity
- Dynamic scaling - Scaling policies
  - Can scale in response to conditions, i.e. system utilization
- Predictive scaling - AWS Auto Scaling
  - Uses machine learning models based on previous data to predict need

## Terms

- ELB: Elastic Load Balancer - Ensure fault tolerance
  - Redistributes traffic
- ASG: Auto Scaling Group - 

