https://app.pluralsight.com/library/courses/dotnet-core-building-cross-platform-applications/

# Course Overview
- Build console apps, services and web apps

# Building Console Apps
## Overview
- Build/run on a variety of platforms
- Switch from project.json (.NET Core RC versions) to MSBuild (.NET Core 1.0 onwards) tooling
- .NET Core is open-source

## The State of .NET Core
- Runtime vs SDK/Tools
- SDK refers to just the dotnet CLI
- .NET Core 1.2/2.0 - netstandard 2.0 (runtime)
- project.json -> MSBuild VS2017 (SDK)
- **Note:** Additions to .NET Core 2.0 e.g. .NET Standard 2.0 support, ASP.NET Core Razor pages, MSBuild support

## Choosing Development Tools
- tools available for cross-platform .NET Core application dev
- single platform: VS Studio 2017 and later, VS Studio for Mac
- cross platform: VS Code, Jet Brains Rider, dotnet cli
- no issue in developers using different platforms to contribute to a project, MSBuild tooling is consistent cross-platform

## How To Get The Latest SDK Builds
- See Microsoft .NET Core website

## Creating a Console App with `dotnet new`
- creating an app that checks links are working on a webpage
- `dotnet new -h` and `dotnet new console`

## The New .NET Core MSBuild Project System
- cf. project.json (old .NET Core config file) with new MSBuild .csproj file
- `project.json` no longer exists but `global.json` can still be used to override config (e.g. specify .net core version to use)
- `dotnet --version` displays the version of .NET Core project is using

## The Goal Is A Clean MSBuild Project File
- The cleaner .csproj file aims to match the simplicity of the previous project.json file
- This is achieved by development of MSBuild which can handle the simpler, cleaner .csproj files

## Build and Run the Console App on a Mac
- `dotnet restore` to restore package dependencies
- `dotnet build` (optional) to build app
- `dotnet run` builds and runs app
- `tree` to view current directory hierarchy 
- `obj\project.assets.json` replaces previous `project.lock.json` file

## Build and Run on Windows
- use the same commands as above for Mac (predictably!)

## Build and Run On Linux via Docker and Custom Docker Images
- `docker run -it microsoft/dotnet:latest` runs a docker container with image containing .NET Core toolchain
- `docker run -it microsoft/dotnet:1.0.3-sdk-msbuild` run specified .NET Core version
- `docker run -it -v $(pwd):/console microsoft/dotnet:1.0.3-sdk-msbuild` mount host machine's volume within the docker container (e.g. to access source code)
- can download and customise an existing docker file as required
- `docker build -t dotnet-sdk-preview4 -f Dockerfile.preview4 .` builds a docker image from a docker file in the current dir
- `docker images | grep dotnet` list available docker images
- `docker run --rm -it -v $(pwd)/CheckLinksConsole:/console dotnet-sdk/preview4` - runs container with the specified image, removing the container after execution completes, map the volume (as previous)
- run the same commands to restore, build and run console app
- **Windows containers** see Nano Server and Server Core which can be used with a Windows container

## You Can Work With Both An IDE and the dotnet CLI
- dotnet CLI was originally built to work with `project.json` file, but since being replaced with the new `.csproj` file it mostly just 'shells' out to MSBuild




