## **Architecture**

The architecture leveraged is shown in the diagram below

![architecture drawio (1)](https://user-images.githubusercontent.com/97596644/179193799-b3b007f0-3905-441b-a2be-d64a018c67b0.png)

### Cognito

Cognito user pools are leveraged to perform authentication. 

### AppSync

AWS AppSync is a serverless GraphQL and Pub/Sub API service. The app subscribes to changes to server updates to provide real time message updates. 

### Lambda@Edge

Lambda is the serverless compute that resolves the QraphQL queries made by the client. Lambda@Edge is a feature of [Amazon CloudFront](https://aws.amazon.com/cloudfront/) that lets you run code closer to users of your application, which improves performance and reduces latency. This specific resource is used to perform SSR.  

### DynamoDB

A DynamoDB NoSql database is used to store the messages.

## Penetration Testing:

### GraphQL

Penetration testing for our GraphQL API can be done using a tool called Burp Suite, which is a tool for performing security testing of web applications. Burp is usually used for testing the security of Restful APIs, but does have an extension for GraphQL known as InQL, which can be found [here](https://github.com/doyensec/inql). 

For our testing, we mainly followed the methodology outlined [here](https://www.youtube.com/watch?v=OQCgmftU-Og).

We found that, although information regarding the schema of our GraphQL API could be obtained, this information can’t be used for any malicious intent. User’s still need to be authorized to even query our /graphql endpoint, blocking them from accessing any sensitive information from any other user. 

If you’re feeling cheeky, you can stress test our GraphQL API further, by exploring some of the options outlined [here](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/GraphQL%20Injection#identify-an-injection-point) ;) 

### Man-in-the-middle Attacks

Amplify Hosting provides encryption for data in-transit by default. All communication between customers and Amplify and between Amplify and its downstream dependencies is protected using TLS connections that are signed using the Signature Version 4 signing process, this is outlined in the AWS documentation [here](https://docs.aws.amazon.com/amplify/latest/userguide/encryption-in-transit.html).

Feel free to download [WireShark](https://www.wireshark.org/download.html) though and try sniffing some of our packets ;)
### Summary

The client interacts with the app 

[Running the App Locally](https://www.notion.so/Running-the-App-Locally-31647b7b82b94a2bafa98b60bea56874)