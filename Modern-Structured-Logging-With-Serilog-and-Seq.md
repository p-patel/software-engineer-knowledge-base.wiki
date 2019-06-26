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
