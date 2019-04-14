https://app.pluralsight.com/library/courses/aws-developer-big-picture/

# What Is AWS?
## The Web Application Conundrum
- Small and big development teams can be limited/slowed down by on-premise infrastructure provisioning and scaling
- Cloud enables on-demand provisioning and scaling

## Hello Amazon Web Services
- Computing services that can be used independently or in combination to run computer programs
- Services provides some kind of computing operation - computing, messaging, storage, routing, or other
- Can be used for web or non-web applications
- No upfront costs for AWS, only charged for usage

## Tracing the Global Infrastructure of AWS
- Deploying globally provides two main benefits - latency and redundancy
- AWS has the most Data Servers in the most geographical regions
- Region | Availability Zone | Data Center - An AZ is a collection of data centers with independent power, network and connectivity.  AZs are connected with high bandwidth connections
- AWS Service Health Dashboard - http://status.aws.amazon.com

## How Does AWS Work?
- Services typically communicate with each other over TCP connections
- All instances can be created in a single Virtual Private Clouds to provide superfast connections through local IP addresses
- Individual AWS services can be added to a system as and when required
- Security Groups secure each instance by providing light 'firewalls' around each instance

## AWS vs. The Rest
- Microsoft Azure - the model is similar to AWS, pricing is similar overall. An advantage to work on Azure when working on a Microsoft technology system
- IBM Bluemix - implements the Cloud Foundary infrastructure specification to avoid vendor lockin and skills are also portable
- Heroku - started as a hosting platform for Ruby on Rails, now supports any major web language and connected services e.g. databases.  App deployment is really simple.  Good for quickly starting off (use for hobby applications?)



