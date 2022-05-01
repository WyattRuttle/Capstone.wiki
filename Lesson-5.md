# Best practices, summary, and review
In our past lessons we discussed some of the general topics such as:
* What is the shared responsibility model?
* How to categorize and identify your assets?
* How to take advantage of monitoring and alerting?

## Two Divisions of an AWS Environment:
### Security of AWS environment: 
AWS provides many services, tools,
and features to secure your entire AWS environment including
systems, networks, and resources such as encryption services,
logging, configuration rules, identity management, and so on.

### Security of hosts and applications: 
Along with your AWS environment, you also need to secure applications that are running
on AWS resources, data stored in the AWS resources, and operating
systems on servers in AWS. This responsibility is primarily managed
by AWS customers. AWS provides all tools and technologies
available on-premises and used by the customer in AWS cloud as
well.


## IAM
### Delete your root access keys
It is recommended that you delete your root access keys so that they are not misused. The root account has unrestricted access to all of your AWS resources. So it would be detrimental to your environment if someone got a hole of your root access key. Instead, you should create a user with the desired level of access and permissions for completing all of your tasks. 
### Enforce MFA
MFA or multi factor authentication is a simple way to add an additional layer of security to your environment. 
### Use roles instead of users
Roles should be used, whenever possible, instead of users. This is important since roles are managed by AWS. The credentials used for roles not stored locally on your AWS instance and the credentials are rotated multiple times a day to ensure security. Whenever possible, move the responsibility of security to AWS. 
## VPC
### Create a custom VPC
The default VPC settings have no restrictions on inbound and outbound traffic. 
### Monitor activity
As we talked about in the VPC lesson, VPC flow logs should be set in place to monitor all traffic in your VPC. 
### Use NAT
Network address translation should be set up so all resources are in a private subnet. The resources that require internet access can use a NAT gateway to access the internet. 
### Use IAM to control access
This is what we spoke about in the last slide. You can control access to your VPC using IAM policies. 
### Use NACL
A network access control list should be implemented to ensure that only necessary traffic is reaching your VPC. An NACL can be used to blacklist a range of IPs. 
### Implement IDS and IPS
Intrusion detection and prevention systems should be implemented 
### Create separate VPCs
VPCs should be created per use case. For instance, there should be separate VPCs for testing and production.


## Security of Data
### Encryption
Encryption is a crucial component of securing data. Both data at rest and in transit should be encrypted. 
### KMS
Amazon has a built in key management service… so… use it! AWS KMS, or key management service, is a hardware and software key management system that can easily scale. 
### Rotate Keys
Keys should be rotated periodically. The longer a key is around, the higher the risk


## Security of Applications
### Use a WAF
A web application firewall should be put in place to filter out unwanted HTTPS traffic from reaching your application. WAF rules should be automated to block common attack patterns such as SQL injections or Cross site scripting.
### Implement AWS Cognito
Cognito is an AWS service that handles the sign in and authentication process. If your application requires a sign in page, it easiest to let AWS handle the security using cognito. Cognito seamlewssly integrates with other AWS services such as CloudWatch and CloudTrail for monitoring. 
### Set up API Gateway
APIs act as the front door for applications to access backend services and data. Amazons API gateway handles the task of processing and accepting all of the API calls and amanges the traffic to your application. 

