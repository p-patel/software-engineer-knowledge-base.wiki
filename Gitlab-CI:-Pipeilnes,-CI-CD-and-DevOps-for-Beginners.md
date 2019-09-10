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
## Building the project locally
- `gatsby build` Gatsby production build - generates JavaScript, minify files
- automate this step using Gitlab

## Short introduction to images and Docker
- n




