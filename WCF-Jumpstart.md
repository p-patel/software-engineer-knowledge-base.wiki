https://app.pluralsight.com/courses/03bd1447-905b-415c-8e57-bdd08853ab34/table-of-contents

# Hello WCF!

...

## Demo: Hello WCF Service
- In Properties | WCF Options 'Start WCF Service Host when debugging another project in the same solution' is selected that enables the WCF Class Library project to be started and debugged
- (Class libraries can also be debugged by using the 'Start external program:' option in Debug and selecting a program that uses the library) - this is what the above option is doing implicitly using the program `WCFServiceHostSVC.exe`
- Debugging also starts up 'WCFTestClient.exe' by setting the Start Options | Command Line arguments


## Demo: Heelo WCF Client
- Use Add | Service Reference to create client proxy

## Demo: Service App Solution Tour
- A distributed system for a pizza ordering system across a distributed chain

## Summary

> **Provide a summary of WCF**
>> WCF allows easy connection of clients and services for remote communications

> **What defines the service boundary?**
>> Service Contract, Data Contracts and configuration

> **What are endpoints composed of?**
>> (ABC) Address, Binding and Contract

> **What are behaviours used for?**
>> They are used to configure aspects of how the service behaves when service messages are received

> **What are Bindings for?**
>> They configure aspects of the communication pipe shared with the client


# Implementing Services
## Service Implementation Overview
- Create a WCF Service library project (a client project is also useful in the solution)
> **What are the high level steps to implementing a WCF Service?**
>> Define Service Contract, define Data Contracts and implement Service class

## Demo: Service Contracts



## Summary
- define service using an annotated interface (ServiceContract, OperationContract)
- define data contracts for operation parameters and return types (usually simple entities to go across the wire)
- define service implementation class


