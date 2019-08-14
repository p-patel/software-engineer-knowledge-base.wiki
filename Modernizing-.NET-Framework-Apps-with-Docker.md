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
- 