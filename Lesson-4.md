# AWS Application Security

The security of the applications that are being used within your AWS environment is often overlooked. It is crucial that you make sure the applications running in your AWS environment are secure from SQL injections, DDOS, intrusions, and other threats. All of the requests applications make to services within your AWS environment and outside of your environment need to be recognized and authorized. 

# Web Application Firewall
The first service we will be talking about is Web Application Firewall or WAF. 
WAF is an AWS service that helps you take control of how traffic reaches the applications in your AWS environment. WAF allows you to create security rules and access control lists to help mitigate threats. Custom security rules can control traffic so that common attack patterns such as SQL injection or cross-site scripting will be blocked. 
### [WAF vs Network Firewall](https://www.fortinet.com/resources/cyberglossary/waf-vs-firewall)
Okay so you might be asking yourself, what’s the difference between a web application firewall and a traditional firewall? So the best way to look at this is to take it back to the OSI model. A WAF is layer 7, or the application layer. However, a network firewall operates at layer 3 and 4. A network firewall is used to protect network traffic like DNS, FTP, or SSH. A firewall separates your network from an untrusted network while a WAF is placed before an application to ensure that trusted traffic is matching the WAFs conditions. 

WAFS are later down the pipeline and they protect against SQL injection, URL attacks, Ajax, and more. A WAF targets web application protocols like HTTP and HTTPS. So, an example of a layer 7 attack would be a SQL injection that is hidden in a web request. A properly configured WAF uses match conditions that will filter out traffic that does not match your conditions. For example, a match condition to stop SQL injections could only allow alphanumeric characters and specific special characters. 

Okay so how do we set up our web application firewall in AWS?
I'm going to try to keep this short with 6 steps. 

Step one you should already have an AWS account with an IAM user. If you don't, go to the following link: https://docs.aws.amazon.com/waf/latest/developerguide/setting-up-waf.html. 

For the first step you need to have an IAM user with administrative privileges. The IAM you set up needs to be able to edit the WAF configuration. Technically, you could just use the root credentials of your AWS account and skip this step, however I’d recommend setting up an IAM that can then edit your WAF. This falls back into previous lesions where we discuss least privilege and access management. 

The second step is to create a Web ACL for your WAF. An ACL as you know is an access control list. An ACL will give you complete control over the HTTP and HTTPS requests sent to your applications. You can block anything from IPs, Countries, request sizes, string matches (or regular expressions), and detect against SQL or XSS. 

The third step is to add a match string rule to your WAF. A match string rule is used to identify specific strings for your application firewall to search for. You can also specify which component of the request needs to be searched. For example, the rule could block a specific file from a URI request using a regex match case. 

The fourth step is to add a rule group. A rule group is a set of reusable rules to add to your access control list. The easiest way to do this is to add an AWS Managed Rules rule group. This is basically a set of rules that AWS has created and manages for you. This way your WAF is kept up to standard and you don’t have to go through the mess of creating a bunch of custom rules. You can also get rule groups from other AWS users through the AWS marketplace.

The fifth step is to configure metrics for your web ACL. To keep track of traffic, your ACL for your WAF should be configured so that its logs are ingested by Amazon Cloud Watch. This will be one of the last steps in the setup wizard and will be on the “configure metrics” page. 

The sixth step isn’t a necessary one in terms of security but it will help you keep the cost down of your AWS environment. The sixth step is to clean up! It's important that you delete all unnecessary rules and associated resources. If you have an additional web acl page make sure to delete it, or you will be charged without gaining additional security. 


The next service we will be discussing is Amazon Cognito
If the AWS environment you are creating consists of a web or mobile app, you can use Amazon Cognito to handle the sign in and authentication process. Amazon Cognito works with social logins such as Apple, Amazon, Facebook, Google, LinkedIn and many more. It only takes a few minutes to sign up and AWS takes care of security, authorization, and synchronization. The best part is the first 50,000 active users are managed for free by AWS Cognito. 

Another benefit of Cognito is since it is a direct Amazon product, it seamlessly integrates with CloudWatch and CloudTrail so any developer can monitor the metrics and log all activities with the API. 

The last service we will be discussing is Amazon API Gateway.
If you are developing an application, it is unlikely you won’t be making any API calls. Amazon’s API Gateway is another fully managed service that AWS provides. AWS API Gateway is used to manage and authenticate concurrent API calls. So, If your application, IOT device, dashboard, or other project needs to make API calls to your AWS database or web app, Amazons API Gateway will handle the security. The API Gateway takes care of all the work by accepting and processing up to hundreds of thousands of API calls at once. A great thing about API Gateway is the first 1 million API calls are free.









