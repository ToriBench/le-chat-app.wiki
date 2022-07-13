## Penetration Testing:

### GraphQL

Penetration testing for our GraphQL API can be done using a tool called Burp Suite, which is a tool for performing security testing of web applications. Burp is usually used for testing the security of Restful APIs, but does have an extension for GraphQL known as InQL, which can be found [here](https://github.com/doyensec/inql). 

For our testing, we mainly followed the methodology outlined [here](https://www.youtube.com/watch?v=OQCgmftU-Og).

We found that, although information regarding the schema of our GraphQL API could be obtained, this information can’t be used for any malicious intent. User’s still need to be authorized to even query our /graphql endpoint, blocking them from accessing any sensitive information from any other user. 

If you’re feeling cheeky, you can stress test our GraphQL API further, by exploring some of the options outlined [here](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/GraphQL%20Injection#identify-an-injection-point) ;) 

### Man-in-the-middle Attacks

Amplify Hosting provides encryption for data in-transit by default. All communication between customers and Amplify and between Amplify and its downstream dependencies is protected using TLS connections that are signed using the Signature Version 4 signing process, this is outlined in the AWS documentation [here](https://docs.aws.amazon.com/amplify/latest/userguide/encryption-in-transit.html).

Feel free to download [WireShark](https://www.wireshark.org/download.html) though and try sniffing some of our packets ;)