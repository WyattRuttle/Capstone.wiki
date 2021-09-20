## Configure AWS environment
In this design project I'm going to create a simple AWS environment.  The AWS environment will consist of two EC2 servers, a load balancer and a log server. The two EC2 servers will be set up at a very minimal level. The load balancer will control their traffic and the log server will host amazon cloud watch for collecting, indexing, and displaying logs.

First I will need to create an AWS account for this project and then spin up my servers. The servers will not be running anything powerful so they should be able to remain in the free tier eligibility. After I start them, I will need to connect them, and get them to start publishing logs.

## Objectives
[Project 1](https://github.com/WyattRuttle/Capstone/milestone/1)