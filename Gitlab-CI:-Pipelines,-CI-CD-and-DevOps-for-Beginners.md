https://www.udemy.com/course/gitlab-ci-pipelines-ci-cd-and-devops-for-beginners/

# Introduction
## Course notes
https://buildmedia.readthedocs.org/media/pdf/gitlab-ci-course-notes/latest/gitlab-ci-course-notes.pdf

## Your First Pipeline
- Analogous to a car assembly line (ordered process, output of one step input of the next, some processes can be completed in parallel) - chasis -> engine -> wheels
- Similarly Gitlab is a tool that helps us to build and release a product from the 'factory'
- 2 large stages - Build -> Test
- `.gitlab-ci.yml` specify jobs, the job is run using the 'gitlab runner' tool
- gitlab will jobs in parallel by default, define 'stages' to order jobs 
- jobs are independent and do not share data unless explicitly specified using `artifacts:`
- artifacts from any step of any build are available in GitLab to download

## Configuring Gitlab CI
- Add an SSH key to the project to push changes remotely to the rep

## Gitlab Architecture
- Gitlab server, Gitlab runners (provides scalability)

# Basic CI/CD workflow with Gitlab CI

...

## Creating a new project
- Web app using Gatsby
- `npm -i g gatsby-cli` install Gatsby
- `gatsby new static-website` create new web app




## Building the project locally
- `gatsby build` Gatsby production build - generates JavaScript, minify files, see /public dir
- automate this step using Gitlab

## Short introduction to images and Docker
- Containers that allow virtualisation
- Build images containing code and all dependencies, when executed it becomes a container similar to a virtual machine
- "Old-fashioned CI Server" - install all dependencies (all tools, packages) which does not allow two versions of the same framework (e.g. NodeJS) on the same CI Server. Docker enables each app to use a custom configuration of dependencies (via a custom Docker image)

## Building the project using Gitlab CI
- Add `gitlab-ci.yml` to repo
- `image: node` use Docker image that includes Node
- use `artifacts:` to specify build artifacts path(s) to retain











