# [What is a VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

Amazon VPC or virtual private clouds is an isolated and secure virtual network within your AWS public cloud network. By default, your VPC is not accessible to the internet until traffic can pass through your AWS firewalls. A VPC is a popular method to create another layer of security to protect cloud resources. 

When building a VPC, it is crucial that it is designed and implemented so that the architecture is secure and scalable. This is almost identical to creating, designing, and implementing a traditional network infrastructure. VPCs, like their physical counterparts, use firewalls, routers, and network segmentation to add security and fault tolerance. However, instead of physical routers and switches, the flow of traffic is defined within the software using virtual routers and firewalls. 


# COMPONENTS OF A VPC:
* Subnets
* Elastic network interfaces
* Route tables
* Internet gateways
* Elastic IP addresses
* VPC endpoints
* NAT
* VPC peering

### SUBNET
A subnet is a piece of a larger network that is logically segmented. To be specific, an IP network is partitioned into smaller networks. This is often done to separate resources within a VPC. For example, a network with a web server and data server may want to create a private and public subnet. Having the web server in the public subnet will allow it to be accessible to the internet, while a data server, which may not need internet access, can be a part of the private subnet where it is less vulnerable. 

### Elastic network interfaces
An elastic network interface is a logical networking component in a VPC that represents a virtual network card. 

### Route Tables
Since a VPC is used to facilitate how traffic enters and leaves the software-defined network, the packets need a set of rules. This is what a routing table is for, it is used to determine where network traffic gets directed. 

Internet gateways
An internet gateway is self-explanatory, it is the gateway for the VPC to connect to the internet.  The gateway converts data from one protocol or format to another. The two main uses of an internet gateway are to provide a destination in the VPC route tables for traffic to connect to the internet and to be used for Network Address Translation for instances that have public IPv4 addresses. 

### Elastic IP addresses
An Elastic IP address is a static and public IPv4 address. Meaning it can be reached from the internet. However, the benefit of an Elastic IP address is that you can use it as a normal IP address for redundancy. By this, I mean that if an instance unexpectedly shuts down, a normal public IP would be lost while an Elastic IP address can be used to remap to a different instance that is running. An elastic IP can also be used in the DNS record for your domain. 

### VPC endpoints
VPC endpoints are virtual devices used to communicate internally within the Amazon network. The traffic does not leave the network so it is not connecting to the internet and it is not using AWS Direct Connect, VPN connection, or a NAT device. VPC endpoints act as a secure way to communicate to services outside of the VPC. This way the user can reach and control sites, services, and other endpoints that the VPC can reach. 

### NAT Gateway

A NAT gateway is used to connect an internal private subnet to services outside of the VPC. NAT Gateways are often used when a service within the VPC needs to connect to the internet for a patch or update. This can also be used in a private manner to connect the VPC to your on-premise network. 

### Peering Connections

Peering connections are used to route traffic between two VPCs. Once set up, the VPCs interact as if they are in the same network. The great thing about Peering Connections is that they can be set up across different regions and different Amazon Accounts. VPC Peering is free so it is a cost-effective and simple way to create redundancy or share resources between regions. The data is encrypted and sent within the AWS global backbone so it is inaccessible from the internet. This reduces threats and increases availability as it is safe from DDOS attacks. 

# [General Security](https://docs.aws.amazon.com/vpc/latest/userguide/security.html)

AWS VPC provides multiple features for securing your VPC and securing
resources inside your VPC, such as security groups, network ACL, VPC
Flow Logs, and controlling access for VPC. These features act as
additional layers of defense while designing your VPC architecture and
are used to increase security and monitor your VPC. Apart from these
features, you have a routing layer available in the form of route tables.


## Security components of VPC

### Security Groups
When you create a VPC, it comes with a default security group. You can create additional security groups for each VPC. You can associate a security group only with resources in the VPC for which it is created.

### Network Access Control List
So a network access control list is very similar to a Security group however it is for a subnet instead of a service. Each subnet in your VPC can be attached to only one NACL. However, one NACL can be attached to more than one subnet.


### VPC Flow Logs
VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC. Each interface has a unique log stream that can then be pushed to AWS CloudWatch. 
Flow logs help:
Diagnosing overly restrictive security group rules
Monitoring the traffic that is reaching your instance
Determining the direction of the traffic to and from the network interfaces


### VPC IAM
 IAM or Identity and access management is a component of VPCs in which Administrators can use AWS JSON policies to specify role-based access. For some actions, you can specify the resources and conditions under which actions are allowed or denied.
