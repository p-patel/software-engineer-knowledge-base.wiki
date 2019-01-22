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

# Course Outline
