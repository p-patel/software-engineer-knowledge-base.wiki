# Introduction

Build automation:
* Compile - e.g. msbuild
* Test - e.g. nunit/xunit
* Package - e.g. nuget pack
* Deploy - msdeploy

Make - first build automation tool (by Stuart Feldman)

## What is Cake?:
Cake - written in C#, cross-platform, extensible
Cake = C# + Make

## Why Cake?:
dependency-tracking model (taken from Make): define tasks and their dependencies
Cake will determine which dependent tasks need to be run for any specified task
ANT/Maven - XML-based Make
Rake/Psake/Fake - extend existing languages with a domain-specific languages (DSL) (Ruby, Powershell, F#)
- Cake DSL: e.g. Task(), IsDependentOn(), RunTarget()
- to go from source to running software
- a tool that makes it easier to invoke external programs, passing parameters to them and gathering their results in a form that can be passed to other programs. Also want the too report and handle any errors from these tools in a consistent way so that you can make decisions from these results (a rich ecosystem of integrations of tools to build and deploy applications, making them available to build scripts)
- tools are imported into build script as nuget packages from any nuget repository

# Getting Started

## How Cake Works
- A Cake script is a C# program

- The Cake Workflow:
- invoke Cake executable with path to script to be run
- Cake reads script, parses the script as a single string and feeds string into C# compiler "Roslyn", which runs it.  A Cake script can reference any C# assembly.  All Cake scripts reference at least Cake.Core.dll and Cake.Common.dll
- instead of referencing assemblies directly, versions of nuget packages are referenced instead (Cake will download all packages on the first run)

## Anatomy of a Cake Script
- a Task accomplishes one thing
- a sample script:

var value = Argument<string>("Name", "DefaultValue");

Task("Name")
    .IsDependentOn("AnotherName")
    .IsDependentOn("YetAnotherName")
    .Does(() => { //work });

RunTarget(value);

- Basic Aliases: Task, IsDependentOn, RunTarget, Argument

## Aliases
- .WithCriteria(...) //must evaluate to true for the associated Task to run
- .ContinueOnError()
- .ReportError(exception => { // error reporting });
- .OnError(exception => { // error handling });
- throw an exception to abort the script
- Setup(CakeContext context => { // before the first task } ); / Teardown(CakeContext context => { // after the last task } );
- TaskSetup(CakeContext context, CakeTask cakeTask => { // before each task } ); / TaskTeardown(CakeContext context, CakeTask cakeTask => { // after each task } );

