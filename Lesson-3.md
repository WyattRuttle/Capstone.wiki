Lesson 3. Securing Servers in AWS

In this lesson, we will be discussing the various features and services AWS provides to secure your servers. For the most part, we will be discussing EC2 instances and the best practices to follow for securing your EC2 instances. 

Since this chapter mainly focuses on EC2 instances, now is probably a good time to tell you what an EC2 instance even is, and why it is so popular in AWS environments

# [What is EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

EC2, or elastic cloud compute is a IaaS (infrastructure as a service) that AWS offers. EC2s provide scalable computing capacity and allow for users to deploy environments without needing to invest in hardware. EC2s are used in many different cases such as web applications, installing various software, running databases, file storage, etc. 

However, before we get into the exact definition of an EC2 Instance I would like to clear some things up. An EC2 instance is basically just another way of saying a virtual machine in the cloud. An instance is a VM that you have root privileges on. Its hosted on a partitioned server in an AWS data center. An instance is just another way of saying a virtual computing environment. 

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html 

Since most AWS environments consist of at least one EC2, it is important that we dive deep into the specifics of EC2 security. 

Before we get too specific, now is a good time to discuss the AWS Shared Responsibility Model. So what is the Shared Responsibility model you ask? Well here is a perfect diagram. In short, AWS is only responsible for software and hardware, while customers are responsible for access management, configuration, data transfer, etc. 
So how does this relate to EC2 security? This means when we are setting up our EC2 instances we need to follow best practices. 

EC2 Best Practices
Least access: 
Unless it’s required, you should ensure that your EC2 instance has restricted access to other instances, as well as restricted access to your network. The least amount of access needed to operate should be provided. It is also crucial that only trusted and required software is installed on your EC2 instances. 
Least privilege:
 You should always follow the principle of least privilege required by your instances. Use should use role-based access for your instances and create roles with limited permissions. User access for your instances should be controlled and monitored. 
Configuration management: 
Use AWS configuration management services to have a baseline for your instance configuration and treat each EC2 instance as a configuration item. This base configuration should include the updated version of your anti-virus software, security patches, and so on. Keep assessing the configuration of your instance against baseline configuration periodically. Make sure you are generating, storing, and processing logs and audit data.
Config continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations. With Config, you can review changes in configurations and relationships between AWS resources, dive into detailed resource configuration histories, and determine your overall compliance against the configurations specified in your internal guidelines. This enables you to simplify compliance auditing, security analysis, change management, and operational troubleshooting.
Change management: 
Ensure that automated change management processes are in place in order to detect changes in the server configuration. Create rules using AWS services to roll back any changes that are not in line with accepted server configuration or changes that are not authorized.


Audit logs: Ensure that all changes to the server are logged and audited. Use AWS logging and auditing features, such as AWS CloudTrail and VPC flow logs, for logging all API requests and AWS VPC network traffic, respectively. 
Network access: AWS provides three options to secure network access for your EC2 instances, security groups, network access control lists, and route tables. An Elastic Network Interface (ENI) connected to your instance provides network connectivity to an AWS VPC. Configure security group rules to allow minimum traffic for your instance. For example, if your EC2 instance is a web server, allow only HTTP and HTTPS traffic. Use network access control lists as a second layer of defense, as these are stateless and needs more maintenance. Use them to deny traffic from unwanted sources. Configure route tables for the subnet in your VPC to ensure that instance-specific conditions are met by distinct route tables. For example, create a route table for internet access and associate it with all subnets that require access to the internet. 
AWS API access from EC2 instances: Quite often, applications running on EC2 instances would need to access multiple AWS services programmatically by making API calls. AWS recommends that you create roles for these applications, as roles are managed by AWS and credentials are rotated multiple times in a day. Moreover, with roles, there is no need to store credentials locally on an EC2 instance. 
Data encryption: Any data that is either stored on or transmitted through an EC2 instance should be encrypted. Use Elastic Block Storage (EBS) volumes to encrypt your data at rest through the AWS Key Management Service (KMS). To secure data in transit through encryption, use Transport Layer Security (TLS) or IPsec encryption protocols. Ensure that all connections to your EC2 instances are encrypted by configuring outbound rules for security groups.


https://towardsdatascience.com/best-practices-for-securing-aws-ec2-instances-4bd656e22462 

Be careful what you install on your EC2. As a user, you are responsible for the application you install. Said applications could contain malware or even just leave ports open that you didn’t know about.

Always use private IP addresses. Even if your EC2 is being used for a public-facing project, you should leverage load balancers to act as a proxy. 

AMI

When you first create an EC2 instance, you get to choose the AMI or Amazon Machine Image. An AMI is a template that is used to create a new instance. This template includes what software will be a part of the instance, what the operating system will be, and what access permissions will be on the machine. It is crucial that the user picks or creates a template that provides the least amount of access permissions that the EC2 will need. 

Here we have a quick diagram of the AMI lifecycle. Once an AMI is created and registered, you can use it to launch new instances. Just like other instances, you can connect to it and use it just like any other server. 

When using an AMI from a third party, you should review it just like any other piece of software. An untrustworthy AMI can leave your environment susceptible to malware. It is also important that you always run trusted software. One way to ensure this is to create a depot of software that you trust. This way users can only download software that has already been checked. 

Additional Tips

Intrusion Detection and Prevention
Systems

EC2 Instance IDS/IPS solutions offer key features to help protect your EC2 instances. This includes alerting administrators of malicious activity and policy violations, as well as identifying and taking action against attacks.


An intrusion detection system or IDS is an important component to consider when securing an EC2 system. It is crucial that your environment is consistently and automatically scanned for changes and anomalies. This way all suspicious activity and violations of your security policy will be automatically reported. 

An Intrusion protection system, or IPS, is like another firewall that will not allow data to enter the environment without first being scanned for malicious content. Luckily, the AWS marketplace has numerous options for both of these systems. 

Elastic Load Balancing Security

An elastic load balancer or ELB distributes incoming traffic automatically. This ensures availability as well as security from denial of service attacks or buffer overflows. ELBs in AWS use encryption centrally which can take some of the load off your EC2 instances. Your ELB can be used to initiate HTTPS connections to your clients. This way there is end-to-end TLS encryption for your instances when they connect to outside sources and all of the load is on the load balancer. 



