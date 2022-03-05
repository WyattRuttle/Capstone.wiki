# [Data Security in AWS](https://aws.amazon.com/blogs/database/best-practices-for-securing-sensitive-data-in-aws-data-stores/ )
## There are two primary ways to classify Data Security in AWS:
### Data at rest
Data that is stored on a system in a digital form. Ex. Data hosted in the cloud or on a local hard drive. 
### Data in transit
In the process of moving from one device or location to another. Ex. data moving across a private network or through the internet. 

So how do we secure these two types of data? Well, luckily, AWS provides numerous services and tools to help secure transiting and resting data. Some of the tools and services that we will go over are:

* Data encryption
* Key Management Services (KMS)
* Access control
* AWS service security features

## [Encryption and Decryption of Data in AWS](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/concepts.html):
 
AWS Encryption SDK uses a process to encrypt data directly. This process is known as Envelope encryption. Envelope encryption is the process of encrypting plain text data with a data key, and then encrypting the data under another key. The second key is known as the “wrapping key”. To choose a wrapping key, a keyring or master key provider is chosen. Data and the data key can be wrapped numerous times, instead of just once. 


## [Securing Data at Rest](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/protecting-data-at-rest.html )

Securing data at rest is the process of encrypting data that is stored on disk. This process is to stop attackers or unauthorized users from accessing sensitive data. If a user or attacker gains access to a storage device that is encrypted, the data cannot be accessed without the encryption keys. 

### Implement secure key management
Enforcing an encryption procedure that defines the storage, rotation, and access control of keys is crucial. AWS key management service or KMS is a great tool to help you manage keys and implement them with your AWS environment. KMS has redundant and reliable storage for keys as well as allows for key-level policies to follow your IAM. In addition to KMS, AWS has CloudHSM. CloudHSM is a cloud-based hardware security module (or HSM) that allows a user to create their own keys for AWS. 
### Enforce encryption at rest
Enforcing encryption at rest is exactly what it sounds like. The only way sensitive data should be stored on the cloud is if it is encrypted. AWS KMS is a great service for implementing encryption on all of your storage devices. AWS KMS works with other AWS services so that they can all encrypt data and continue to communicate with each other. Many components have built-in encryption settings to make this as easy as possible. For instance, Amazon S3 can be set to encrypt data by default. A great way to make sure your environment is using encryption is to set up AWS-managed config rules to automatically check that instances, buckets, and volumes are using encryption. 
### Enforce access control
Enforcing access control is another important step to make sure data is not tampered with or inappropriately accessed. To audit data, AWS has numerous services that can detect access records. Some of these services include CloudTrail, service level log, and S3 access logs. In addition to detection, access control can become mandatory using S3 glacier Vault lock and S3 object lock. The access control can be severe enough so that even a root user cannot change the compliance options until they expire.
### Audit the use of encryption keys
Each use of AWS KMS keys is logged in AWS CloudTrail. It is important to go through this data and make sure nothing is being mismanaged. A great way to audit this is to send AWS CloudTrail logs to Amazon CloudWatch Insights so that they can be visualized, cleaned, and monitored. 
Use mechanisms to keep people away from data
Users should use services instead of having direct access to instances. For instance, users could have access to a dashboard to query data instead of direct access to the data storage. AWS Systems Manager Automation is a great way to create these abstractions over and over again. 
### Automate data at rest protection
 AWS Config Rules and AWS Security Hub can be leveraged to automatically verify that all data at rest is encrypted. They can also be leveraged to modify settings and systems to remediate non-compliance. 

## [Securing Data in Transit](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/protecting-data-in-transit.html) 
Secure key and certificate management
It is extremely important that encryption keys and certificates are stored in a secure manner and are rotated routinely. Luckily, AWS offers a service known as AWS Certificate Management or ACM. This service helps deploy, manage, and provision TLS certs. AWS Certificate Manager can also be used to automatically renew certificates.
Enforce encryption in transit
AWS APIs already use encryption when communicating with each other. All of the traffic is sent using TLS. TLS or transport layer security is defined as a protocol that establishes an encrypted connection to an authenticated peer. By using security groups, you can set up AWS to automatically block communication with HTTP and request the use of HTTPS to ensure encrypted transit. HTTP traffic can also be redirected to HTTPS using Amazon CloudFront or an Application Load Balancer. Another way to ensure security is to use a VPN when connected to your VPC remotely. 
Authenticate network communications
All communication over the network should be authenticated. By this, I mean that all devices that interact with each other should use protocols that support authentication. In combination with this,  Amazon GuardDuty can be used to automatically detect out-of-the-ordinary network traffic. 



