![Blockchain Log Mind Map](https://user-images.githubusercontent.com/54773930/133003217-e793de6a-02c8-45e9-b89e-35b32a25d47d.png)
## Secure System Logs with Blockchain Decomposition
1. Set up an AWS Environment
2. Consists of two EC2 servers, a load balancer, an RDS server, and a Log Server
3. Set up CloudWatch on the Log server
4. Secure CloudWatch logs with blockchain
5. Use HyperLedger Fabric as the framework for the blockchain

### EC2 Servers
These along with all of the other servers are used to generate metrics to view with the CloudWatch console.
### CloudWatch Log Server
This will monitor the logs from the Amazon EC2 instances. The logs will then be secured via blockchain.
### HyperLedger Fabric
This framework will be leveraged to create the private/permissioned blockchain that will secure the system logs. 
### Create own blockchain
I have never created a block chain so this is far fetched but it would be great to have a custom private blockchain specifically made for securing system logs. 
### Amazon Kinesis
Collect data and send it continuously to Amazon Kinesis Data Firehose. Marked yellow as this set up is not neccessary. I should only need CloudWatch to collect, query, and visualize the logs.
### ELK Stack
Another addition to the project that is not necessary but could be used to the range in which block chain could be used. 