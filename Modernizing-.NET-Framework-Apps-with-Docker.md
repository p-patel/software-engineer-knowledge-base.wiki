# Packaging ASP.NET Apps for Docker
## Introducing App Modernization with Docker on Windows
- Containerise ASP.NET apps using Docker (Windows containers)
- Modernise .NET Framework monolith in stages: .NET Framework app in Docker unchanged, then break app into parts which are containerised separately and using Docker to plumb them together, end up with a distributed application with a single way to build, distribute, deploy, manage and monitoring every part of the app
- Will use every part of Docker: Dockerfiles, images, containers, registries, swarms

## Principles of Modernizing .NET Framework Apps
- Modernisation is a spectrum: from run legacy apps as-is in Docker to re-architecture as event-driven micro services
- Mix containers with existing services: (run some parts in Docker connecting to other components outside of Docker as external services)
- Container-first design: add features by using registries of packaged apps (minimise writing custom code) e.g. async messaging, self-service reporting and self-service content management and only write business-domain specific code.
- Environmental consistency: processes and tools to deploy, manage and monitor app are the same across dev, test and prod environments

## How the Demo WebForms App Will Evolve in the Course
- A web app to register for a webinar
- Options to run the web app in a container
- Run the SQL Server db in a container
- Breaking out features from monolith into separate containers: a message queue, document db, cms, moinitoring, then structure the app using Docker Compose (defines a distributed system) which can be used from local laptop to multi-node clusters and finally deploy app to cloud using the same artifacts used during dev using Docker Swarm
- Starting point: ASP.NET Web app and Setup project that produces an MSI installer
- Define all deployment steps by creating a Dockerfile
- Initially using existing MSI

## Packaging .NET Apps in Docker Using MSIs
* Core project: logging
* Model project: entity models
* Web project: MVC web app
* Setup project: Uses WXS to generate the MSI
- Build uses WXS to produce MSI which deploys all directories, files and IIS website for the app.  MSI will be used in Docker file
- Docker is a text file that specifies steps to package an app
- `FROM microsoft/aspnet:windowservercore` - specifies a Docker image with Windows Server Core, IIS and ASP.NET already configured
- `COPY output/SignUp.msi .` - copies local file to Docker instance
- `RUN powershell Start-Process .\Signup.msi - Wait` - runs MSI installer and waits for completion before Docker moves on  
- Docker will package the app from this file, packaging it called 'building an image'

## Running ASP.NET Web Apps in Windows Containers
- `docker image build --tag webinar-app:v1 .` - generates an image with a tag and using the input files in the current dir
- a Docker image is a portable unit that is sharable (need Windows Server or Windows 10 with Docker to run Windows containers)
- `docker container run --detach --publish 80 webinar-app:v1` runs a container in the background as a service routing traffic from the host's specified port to the container using the specified docker image
- `docker container ls` lists all running containers
- `docker container inspect 415` displays information about the specified container with id beginning '415'
- browse to container's ip address to view the web app

## Limitations Using MSIs to Build Docker Images
- Installation and configuration is opaque, hidden within the MSI file (e.g. port the app listens on, the path it is installed to etc.)
- Alternative is to use a container to build and package the app from source using XCOPY:
1. Use a container to compile & publish the app from source
2. Deploy the published app to create a docker image
- Produces a more comprehensive Docker file that describes how to build and package the app

## Compiling .NET Apps from Source in Docker Containers
- 


## Module Summary
- Image2Docker for apps in 'maintenance mode', an open-source Powershell module (requires no app source code!)

# Running SQL Server Databases in Containers
## Introducing SQL Server Containers on Windows
- Database is often a bottleneck in app development - updates and deployments are often handled outside of the usual app build and deployment processes
- SQL Server can be containerised to spin up dev dbs and to deploy production dbs
- To persist data, Docker is configured with volumes for persistance so that short-lived SQL containers still persist db data
- A SQL Server dockerfile can be used to produce an image to deploy a consistent, reproducible db using a consistent process

## Packagin Database Schemas into Docker Images
- Using `mssql-server-windows-express` image which comes with a production licence
- 
