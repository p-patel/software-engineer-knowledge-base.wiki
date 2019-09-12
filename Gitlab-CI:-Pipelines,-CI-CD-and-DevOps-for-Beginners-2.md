## Merge requests - Your first merge request
- Create feature branch (e.g. new title), commit new title change, submit MR (inc. optionally delete source branch)
- Select 'Merge when pipeline succeeds'
- On merge, master branch pipeline will run
- ````only:
    - master 
    - merge_requests```
Marks jobs for the build & test stages (make it explicit which cases/branches the job will be executed

## Assignment: Working with Merge Requests 
== IMPORTANT!  ==

Before starting this assignment, you first need request access to the following project with your Gitlab CI project.

Please note that this is a manual process and may take up to 48 hours to complete. I am sorry for the delay. Thank you for your understanding.

https://gitlab.com/gitlab-course-public/my-static-website
Questions for this assignment

== TODO ==

Reviewing changes others have made

Note: This exercise depends on other students and may not always be available. Feel free to invite friends / colleagues to help you.

Go to this repository are review any open merge requests: 

https://gitlab.com/gitlab-course-public/my-static-website/merge_requests


Try at least one of the following:

- giving the merge request a thumbs up ? showing that you agree with the changes proposed

- writing a comment / following the discussion on previous comments

- merge a Merge Request that is still open. The merge request may need a specific number of thumbs up before merging is possible.

What you have just did is called a Code Review and is a common best-practice while writing code. If you are new to code review, consider reading the following first: https://www.atlassian.com/agile/software-development/code-reviews


== QUESTION ==

Which Merge Request did you review? Paste the URL below.

== OBSERVE ==

Broken merge request

Please look into this merge request

https://gitlab.com/gitlab-course-public/my-static-website/merge_requests/2

== QUESTION ==

Why cannot this Merge Request be merged?

== Making a small change ==

Clone the repository and make a new br

anch.

Inside the branch implement a small feature, whatever you like.

For example:

- change a template and add a new paragraph of text


== QUESTION ==

What is the name of your branch?

== Opening a merge request ==

Go ahead an open a new merge request with your new feature.


== QUESTION ==

What is the URL to your merge request?

== Conclusion / Feedback ==

It might take a few days until your Merge Request has been reviewed by others / merged.

I hope you have enjoyed this assignment and that it was allowed you to practice your skills.

Please let me know how did you like it, if you feel you have learned something new. Any feedback on how to improve is welcome!

## Dynamic environments
- Staging, prod are for the master branch
- To deploy a branch to an environment we need another environment 'review'
- Working with multiple branches at a time we need to dynamically create envs for each branch to review the changes made, optionally run additional tests and reviewed by non-developers (e.g. testers, PO/PM, domain experts etc.)
- create 'deploy review' stage
- ```deploy review:
  stage: deploy review
  only:
    - merge_requests
  - environment:
    name: review/$CI_COMMIT_REF_NAME
    url: https://instazone-$CI_ENVIRONMENT_SLUG.surge.sh
  script:
    - npm i -g surge
    - surge --project ./public --domain $STAG?ING_DOMAIN-$CI_ENVIRONMENT_SLUG.surge.sh
```
- MR of a feature branch will trigger its deployment to new dynamic environment

## Destroying environments (Clean-up after the Merge Request)
- Dynamic envs need to be cleaned up after MR has been accepted
- `surge teardown vancouver.surge.sh` deletes surge deployment
- ```
stop review:
  stage: deploy reviewer
  only:
    - merge_requests
  variables:
    GIT_STRATEGY: none
    script:
      - npm i -g surge
      - surge teardown instazone-$CI_ENVIRONMENT_SLUG.surge.sh
    when: manual
    environment:
      name: review/$CI_COMMIT_REF_NAME
      action: stop

deploy review:
  ...
  environment:
    ...
    on_stop: stop review
    ...
```
- stop review is triggered on merge
- `when: manual` also allows Gitlab to trigger the job
- `GIT_STRATEGY: none` prevents a git checkout

## before_script & after_script configuration
- `before_script` runs before the normal script block
- can be defined globally or locally within a specific job
- ```
...
before_script:
  - echo "Deployming to production"
...
```
- use cases: install dependencies for a specific job, instead of muddying the `script:` block
- `after_script` local dir has been set back to default, commands are executed in a separate context from `before_script` and `script`
- https://docs.gitlab.com/ee/ci/yaml/#before_script-and-after_script

## Recap & conclusion
- MRs, environments, track version in each env
- Env vars (inc. pre-defined env vars)
- Caches, Docker images

# YAML Basics
## Overview
- Understand existing pipelines from a YAML perspective
- Important YAML language features
## Understanding YAML







