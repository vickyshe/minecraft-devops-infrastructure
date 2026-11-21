<b>Minecraft Server Architecture</b>

Project Status: Planning
Document Version: 0.1
Project Type: DevOps / Infrastructure Engineering

1. Project Overview

The goal of this project is to design, build, deploy, and maintain a self-hosted Minecraft Java Edition server using modern DevOps technologies and practices.

The infrastructure will be developed incrementally, starting with a locally containerized Minecraft server, followed by k8s orchestration, monitoring, deploy automation, and potential migration to a cloud environment.

Project Objectives

Gain hands-on experience with containerization and container orchestration.

Build a custom container image and write k8s manifests independently.

Configure networking between the Minecraft server and its clients.

Implement persistent storage for Minecraft world data.

Set up infrastructure monitoring.

Automate container image builds and deploys.

Document technical decisions, incidents, and troubleshooting procedures.

2. Infrastructure Architecture

2.1. Operating System

Selected Environment: Ubuntu Linux via WSL2 on Windows 11.

Reasons for choosing Linux:

Stability and reliability: Linux is widely used in server environments and supports long-running services.

Resource efficiency: Linux can provide a relatively lightweight server environment. However, WSL2 uses virtualization, so actual performance depends on the configuration.

Flexibility: Linux allows extensive customization of the environment, process management, file systems, and networking.

DevOps compatibility: Most containerization and orchestration technologies are primarily designed around Linux environments.

Automation: Linux provides convenient tools for Bash scripting, process management, and infrastructure automation.

Initially, the Minecraft server will be hosted locally inside Ubuntu running on WSL2.

2.2. Containerization: Podman

Selected Tool: Podman.

Reasons for choosing Podman:

Supports container execution without requiring a continuously running central daemon.

Supports rootless containers, allowing containers to run without root privileges on the host.

Supports OCI-compliant container images.

Allows custom container images to be built using Dockerfiles.

Provides an opportunity to explore container security practices.

Running containers in rootless mode reduces risks associated with privileged container execution, but it does not guarantee complete security.

Planned Implementation:

Create a custom Dockerfile.

Select a suitable official base image with a Java Runtime Environment.

Install and configure the official Minecraft Java Edition server software.

Build a custom container image using Podman.

Run the container locally.

Verify server accessibility and Minecraft client connectivity.

Prebuilt Minecraft server images maintained by third parties will not be used.

However, official base images and official Minecraft server software may be used.

2.3. Container Orchestration: k8s and Minikube

Selected Tools: k8s and Minikube.

Reasons for choosing k8s:

Automated recovery of failed containerized applications.

Container lifecycle management.

Declarative infrastructure configuration.

Configuration and storage management.

Portability across k8s environments.

Hands-on experience with container orchestration.

Minikube will be used to create a local k8s cluster.

Planned Implementation:

Create a local k8s cluster.

Write k8s YAML manifests independently.

Deploy the Minecraft server to k8s.

Configure a k8s Service.

Implement persistent storage.

Test Pod recovery after failures.

Verify Minecraft world persistence after Pod recreation.

Both deploy and StatefulSet will be evaluated.

The final choice will depend on the Minecraft server's state management requirements.

Initially, only one Minecraft server instance will be deployed. Multiple independent Pods should not write to the same Minecraft world simultaneously without an architecture specifically designed to support this.

2.4. Persistent Storage

Minecraft is a stateful application.

World data, configuration files, and other required information must be stored independently of the container lifecycle.

Local Environment:

Podman volumes or bind mounts will be used to preserve persistent data.

k8s Environment:

A PersistentVolumeClaim (PVC) will be configured to store Minecraft world data.

Objectives:

Preserve Minecraft world data when containers or Pods are recreated.

Keep application data independent of container lifecycle.

Allow container image updates without losing world data.

A backup strategy will also be developed.

Persistent storage does not replace backups and does not automatically protect against data corruption.

2.5. Development Environment&: Visual Studio Code

Selected Tool: Visual Studio Code with WSL integration.

VS Code will be used for:

Writing Dockerfiles.

Creating k8s YAML manifests.

Managing configuration files.

Developing Bash scripts.

Working with Git.

Maintaining technical documentation.

All major infrastructure configurations will be written independently.

3. Networking Architecture

3.1. Stage 1. Local Container deploy

Initially, the Minecraft server will run inside a Podman container hosted on Ubuntu WSL2.

Minecraft Java Edition uses TCP port 25565 by default.

Container port publishing will be configured to allow the Minecraft client running on Windows to connect to the server.

3.2. Stage 2. Local k8s deploy

After migrating the server to k8s, a k8s Service will be configured.

The following Service types will be explored:

ClusterIP

Provides an internal IP address for communication within the k8s cluster.

It will be used to understand internal k8s networking.

NodePort

Exposes a Service through a port on a k8s node.

It will be evaluated as an option for local connectivity.

LoadBalancer

Provides external access to a Service when supported by the underlying infrastructure.

In Minikube, LoadBalancer functionality will be explored using minikube tunnel.

A local LoadBalancer does not automatically provide a publicly accessible internet IP address.

For local testing, kubectl port-forward may also be used.

3.3. Stage 3. External Access

After successfully deploying the server locally, migration to a VPS or cloud environment will be evaluated.

External player connectivity will require:

A public IP address or another suitable networking solution.

TCP port configuration for Minecraft.

Firewall and network security rules.

Restricted administrative access.

Secure handling of sensitive configuration data.

The final external networking solution will be selected after evaluating the available options.

4. Infrastructure Monitoring: Prometheus and Grafana

Monitoring will be implemented using the following tools.

Prometheus

Prometheus will be used to collect and store infrastructure metrics.

Planned Metrics:

CPU utilization.

Memory usage.

k8s Pod status.

Container restart counts.

Infrastructure component availability.

Grafana

Grafana will be used for metrics visualization.

A custom dashboard will be created to monitor the Minecraft server and its supporting infrastructure.

The possibility of displaying application-specific metrics, such as the number of connected players, will also be explored.

Additional exporters or other integrations may be required to collect Minecraft-specific metrics.

5. CI/CD Automation

Planned Tool: GitHub Actions
Container Registry: Docker Hub

Once the basic infrastructure has been implemented, a CI/CD pipeline will be developed.

Continuous Integration

The CI pipeline will focus on:

Validating configuration files.

Automatically building container images.

Testing container images.

Publishing images to Docker Hub.

Continuous Delivery / deploy

The deploy pipeline will focus on:

Automating Minecraft server updates.

Verifying successful deploys.

Monitoring application health after updates.

Developing recovery procedures for failed deploys.

Docker Hub credentials will be stored securely using GitHub Actions Secrets.

Passwords, access tokens, and other sensitive information must not be committed to the Git repository.

6. Cloud Infrastructure: Terraform

The final project stage will explore hosting the Minecraft server on remote infrastructure.

Planned Tool: Terraform.

Terraform will be used to declaratively manage infrastructure resources, provided that the selected infrastructure provider supports the required capabilities.

Potential Tasks:

Provisioning virtual machines.

Configuring network resources.

Managing infrastructure settings.

Creating reproducible infrastructure deploys.

The cloud or VPS provider has not yet been selected.

7. External Interaction

After local testing, the infrastructure may be made accessible to external Minecraft players.

Main Objectives:

Enable Minecraft client connections over the internet.

Configure secure network access.

Test server stability with multiple connected players.

Monitor infrastructure resource usage.

Preserve Minecraft world data.

Establish recovery procedures for infrastructure failures.

8. Troubleshooting and Incident Documentation

Technical problems encountered during development will be documented as individual incidents.

Each incident report will contain:

Incident ID: A unique incident identifier.

Description: A description of the issue.

Expected Behavior: How the system was expected to behave.

Actual Behavior: What actually happened.

Investigation: Troubleshooting steps and diagnostic procedures.

Root Cause: The identified cause, if determined.

Resolution: Actions taken to resolve the issue.

Prevention: Potential measures to prevent recurrence.

Relevant commands, logs, and screenshots will be included where appropriate.

The objective is to demonstrate practical troubleshooting skills and a structured approach to infrastructure problem-solving.

9. Implementation Roadmap

Stage

Task

Expected Outcome

1

Architecture planning

Initial project documentation

2

Dockerfile development

Custom Minecraft container image

3

Local deploy with Podman

Running Minecraft server

4

Persistent storage configuration

Persistent world data

5

k8s deploy

Minecraft Pod and Service

6

k8s storage configuration

PersistentVolumeClaim

7

Infrastructure monitoring

Prometheus and Grafana dashboard

8

CI/CD implementation

Automated builds and deploys

9

Cloud infrastructure

Remotely accessible Minecraft server

10

Troubleshooting

Documented incidents and recovery procedures

10. Current Project Status

Current Phase: Stage 1 — Architecture Planning

The project is currently in the planning phase, focusing on infrastructure design and technology selection.

Next Steps:

Initialize the GitHub repository.

Publish the initial architecture documentation.

Prepare the custom Dockerfile.

Build the first Minecraft server container image.

This document will be continuously updated as the project evolves.