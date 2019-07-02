https://app.pluralsight.com/library/courses/modern-structured-logging-serilog-seq/

# Introduction to Structured Logging
## Module Overview
- Logging of structured data instead of traditional simple text logging
- Enables querying of structured logged data instead of just regex-based searches of text logs
- Using Serilog write:
1. unstructured log data to traditional text file
2. structured log data to a NoSQL store
- Log using named properties and values
- Log to multiple log stores
- Write structured log data to Seq using Serilog and query using Seq web user interface
## Why Structured Logging?
- Simple, unstructured, textual data is restricted to searches using regex. It may also be across multiple files/disks/data centres (e.g. text file per day/ per data centre)
- Structured logging enable more sophisticated querying
## Introducing Serilog
- Serilog can be configured to log to text files, NoSQL store and even multiple stores
- Example `Log.Information("Added user {NewUser}", userObject)`
- Can then query based on values of NewUser properties
- Logging stores inc. console, (rolling) text files, SQL dbs, NoSQL dbs
## Introducing Seq
- Seq server enables logging to be stored using http/https and includes a web interface for browsing and querying log messages
## Module Summary
- Why structured logging?, introducing Serilog, introducing Seq

# Serilog Fundamentals
## Getting Started With Serilog
- Install Serilog nuget package
- Create a configured `ILogger` to log messages, e.g.
```
ILogger logger = new LoggerConfiguration()
  .WriteTo.Console()  // configures a sink
  .CreateLogger();
logger.Information("Add user");

Log.Logger = logger; // stores logger in Serilog static property

// can instead now log using...
Log.Logger.Information("Added user");
```

## Logging to a Single Text File
- use `WriteTo.File("logfile.txt")'` in fluent syntax to log to file instead of console
- create custom log format using template string e.g. `"{Timestamp:yyyy-MMM-dd HH:mm:ss.fff zzz} [{Level}] {Message}{NewLine}{Exception}";` and use custom template in configuration e.g. `.WriteTo.File("logfile.txt", outputTemplate: customTemplate).CreateLogger();`
- change default log file max size e.g. `WriteTo.File("logfile.txt", fileSizeLimitBytes: 300);` can also set to `null` for no limit size

## Logging to Multiple Rolling Text Files
- create a new rolling daily log file with date appended to filename: `.WriteTo.RollingFile("rollinglogfile.txt").CreateLogger();`
- set retained file count limit: `.WriteTo.RollingFile("rollinglogfile.txt", retainedFileCountLimit: ").CreateLogger();`

## Logging Structured Data
- log structured data using named properties e.g. `Log.Information("Added user {UserName}, Age {UserAge}", name, age);` stores properties as structured data that can be queried if the underlying sink/data store supports it, otherwise data value is stored in the log
- storing scalar data: boolean, numbers, strings, dates/times and others categories.
- storing collections and objects: IEnumerable, Dictionary<string, int> (where dictionary key must be a scalar type); objects that is not a scalar type or supported collection type will be logged using the `.ToString()` representation of the object
- retaining object structure: use destructuring operator (individual properties of the class will be stored) `Log.Information("Color is: {@Color}", faveColor);`

## Simple Scalar Values
- Log string uses named properties e.g. `{UserAge}`
- scalar types include int, string, datetime, guid

## Collections and Objects
- collections are enumerated and logged (ensure key in a Dictionary is a scalar type)
- objects are stored using `ToString()` which can be over-ridden (alternatively use destructuring operator)

## Destructured Objects
- syntax `{@Color}` in log format string which will destructure the object type into its properties which will be queryable when stored in a compatible sink
- can specifying destructuring in logger configuration e.g. `new LoggerConfiguration().Destructure.ByTransforming<Color>(x => new {x.Red, x.Green}).WriteTo.Console().CreateLogger();`

## Provided Logging Sinks
- Sinks are a place to store log messages
- Examples: azure table storage, console, couchdb, elasticsearch, file/rollingfile, log4net, mongodb, seq, windows event log etc. (file sinks, on-premise service or hosted service)

## Writing and Querying Structured Log Data With RavenDB
- install RavenDB Serilog sink Nuget package and dependencies
- configure and initialise RavenDB `DocumentStore`
- configure Serilog logger `ILogger logger = new LoggerConfiguration().WriteTo.RavenDB(logDocumentStore);`
- example log `Log.Information("Added user {@NewUser}", userToAdd);`
- logged data is now queryable in RavenDB

## Module Summary
- 