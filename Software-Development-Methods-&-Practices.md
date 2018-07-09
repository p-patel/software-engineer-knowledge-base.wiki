# Architecture & Design
	- https://www.w3.org/DesignIssues/
	- Domain-driven design
		- https://stackoverflow.com/questions/1222392/can-someone-explain-domain-driven-design-ddd-in-plain-english-please/1222488#1222488
	- Service-oriented architecture
	- https://docs.microsoft.com/en-us/dotnet/standard/modern-web-apps-azure-architecture/architectural-principles
	- Onion architecture / clean architecture
		- http://jeffreypalermo.com/blog/the-onion-architecture-part-1/
		- https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html
		- https://github.com/ardalis/cleanarchitecture
	- Microservices
		- http://aka.ms/MicroservicesEbook
	- Repository Pattern
		- http://deviq.com/repository-pattern/
	- Ideally, business rules and logic should reside in a separate project, which should not depend on other projects in the application.

# SOLID principles, DRY
	- Entity classes / business objects + utility/helper classes
	- respository, services, presentation layer
		- https://stackoverflow.com/questions/5015925/correct-use-of-repository-service-classes
	- Dependency injection
		- Composition root
			- Stateless object graph (utility/helper classes)
				- Your object graphs should be stateless, and runtime data should be passed through an existing object graph using method calls.
				- https://dzone.com/articles/stateful-or-stateless-classes
		- read 'Dependency Injection in .NET' by Mark Seemann 
# Inversion of control framework
	- callbacks, events, dependency injection
# DDD design principles
# Unit & integration testing, TDD/BDD
	- https://codeutopia.net/blog/2015/03/01/unit-testing-tdd-and-bdd
# The Joel test
# Design patterns
	- Creational
		- ...
	- Structural
		- ...
	- Behavioural
		- ...
	- Unit of Work
# Code smells
# Building reusable libraries/frameworks vs. an application
# TDD
	- read The Art of Unit Testing: with examples in C# by Roy Osherove
# Agile methods
	- agile games
# Continuous integration
	- Bitbucket
	- VS Team Services
		- https://www.appliedis.com/video-build-a-devops-cicd-pipeline-in-under-an-hour-with-vsts/
		- https://www.youtube.com/watch?v=U1yU0rt6ih0&index=3&list=PLl9PFwBth8dkUs1NYMaF_FGBlPPqeePBJ
		- https://www.youtube.com/watch?v=jkZ4fp34TaI
		- https://www.youtube.com/watch?v=znpUM1-z8VY

		- build
			- bower?
			- sonarqube
			- build docker image
				- docker images - docker hub / azure container registry
			- push docker image
		- release
			- deploy docker image
	- GitHub, Jenkins, Octopus Deploy, Packer, Terraform, Artifactory and Ansible, Puppet
# Productivity & Quality
	- sublime text editor
	- code snippets (in VS.NET and Atom)
	- prettify
	- set up eslint config file - airbnb, prettier