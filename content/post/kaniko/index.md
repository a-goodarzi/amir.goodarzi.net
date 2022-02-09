---
title: Secure and fast Docker image creation with Kaniko"
date: 2022-02-09T19:29:25+03:30
image: "Kaniko-Logo.png"
published: false
draft: true
draft: true

categories: [
"DevOps",
"Docker"
]
tags: [
"Kaniko",
"Docker",
"CI",
"CD",
"CI/CD",
"Kubernetes"
]
---
# Use cases
[Kaniko](https://github.com/GoogleContainerTools/kaniko) creates **Docker images** inside a container or Kubernetes. If you face any of these issues, then this article will help you to mitigate them:

- If you are building images on a shared machine or runner, you may be able to reduce the risk of security breaches. There are several methods for building images. You might be able to write some bash scripts, Ansible playbooks, or some sort of script into your CI/CD provider to do something like `docker build -t blahblahblah:v0.0.1 -f SomeSortOfDockerfile`. You can run this command from your bash or from a container (Docker in Docker). Neither of them is suitable for shared environments. First, imagine a scenario where another user/developer/pipeline gains access to your code, or you need to access some critical data from a database, or maybe you need to get some critical credentials (or keys) from another source. This could lead to a disaster. Your code could be accessed by others, your database data could be leaked, or someone could steal your keys. This is the worst nightmare for a security and operations team.


- Reduced build time is another feature you may be interested in. Servers (runners) are sometimes a problem for DevOps teams due to the long running time of a build process. You may have a bad day if your codebase is huge and you have many dependencies to get from the internet.
No one (I mean the DevOps or SRE teams) wants to get another ticket from the Dev team about "our build pipelines are slow. we are on a force and hotfixes should be merged into production ASAP".


- Perhaps you have a limited budget for infrastructure, so you rely completely on your Kubernetes cluster. From the database to the environment for building Docker images. (Pro tips: Do not deploy anything on Kubernetes. In the future, I will write about it. Databases could be run on Kubernetes, but don't do that)

We have **Kaniko** to fix these issues. Although it's not a superhero, it can make us the company's superhero.

# Overview 

## what is Kaniko
Kaniko is simply a Docker image builder. You may not be satisfied with this introduction, but this is what Kaniko is all about. Build images and push them to a registry from Dockerhub, ECR, ACR or your own container image registry.

## How does it work?
It's super easy to use. Extract the base image file system first. Run each of the instructions (COPY, ADD, RUN) into the base image's file system. It would create a snapshot of the current state of the file system, add newly added or changed files to the base image, and update the image metadata. Quite useful. No? Not until you learn how to use it.

## How does it help us?
### What we had
I will use this opportunity to share how our CI/CD infrastructure in [Alibaba Travels](https://www.linkedin.com/company/alibaba-travels/) was deployed and what we did to make it more reliable. We have just migrated several projects to this new structure, but there are still many more that must be done.

Returning to the main topic, we have projects from different stacks. We use everything from Dotnet Core to Nodejs and Python. Previously, all projects used a shared runner, which ran on Gitlab Continuous Integration. There are several shell and Docker runners installed on that beefy server (to reduce failure risks, they are still available but we are planning to migrate them). These are the types of runners used by the projects. Obviously, projects that run build proccess on Docker will have access to the Docker socket, and on pipelines, all people within that runner can see each other and even grant shell access to another container. 

## The danger zone
This could lead to reading some data and maybe codes. Shell runners are also available. They provide shell access to the runner and can do whatever they want to the gitlab-runner user. Several reasons led us to move our runners to Kubernetes. Better control of each project's resources, better control of the network, isolation between containers, and more.
###
I will write a dedicated post about this soon. This Infrastructure is two risky and not reliable. We needed to change it ASAP. 

### The problem
Everything works fine after we create several Kubernetes runner, but another issue raises. You cannot mount the Docker socket of the host to container. It's too damn risky. YOU ARE GOING TO MAKE ACCESS TO ANY RUNNGING CONTAINER. Some of you could said OK that's fine we could create dedicated machines for runners (which is a costly solution). Plus, Can you mount a single Docker socket to several container? Not so easy, in addition you have to deal with security context and create more holes in to the system. 

###What we need

This is when the Kaniko helps us to close these holes. My first attempt after implementing the Kaniko was take 21 minutes to build a Docker image from a Dotnet application. Without the kubernetes runner it take 3 and half minutes. this also increased to 45 minutes for a Nodejs application. That application takes 11 minutes to build on our shared runners.

**This is the disaster.** 

we want to make it more reliable but we makes take much longer. 
## Using Kaniko
for building you need 3 things
- a Dockerfile and source code called build context
- a registry to push to
- Kaniko