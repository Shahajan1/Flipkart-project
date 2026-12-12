# Flipkart Clone --- DevOps Deployment Project

A hands-on DevOps project demonstrating how to containerize a MERN-based
e-commerce application, automate deployment with Jenkins, and host the
application on AWS using an Application Load Balancer and an Auto
Scaling Group.

> **Project type:** Learning / portfolio demonstration\
> **AWS Region:** Europe (Stockholm), `eu-north-1`\
> **Application:** Flipkart-style MERN stack clone\
> **Deployment model:** Docker Compose on Amazon EC2

## Project objectives

-   Containerize the frontend and backend using Docker.
-   Run the application services with Docker Compose.
-   Configure Nginx to serve the frontend and proxy API requests to the
    backend.
-   Create a Jenkins pipeline to build and deploy the application.
-   Trigger Jenkins builds from GitHub push events using a webhook.
-   Deploy the application on an EC2 instance.
-   Route public HTTP traffic through an AWS Application Load Balancer.
-   Configure an EC2 Auto Scaling Group and attach it to the ALB target
    group.

## Technology stack

  -----------------------------------------------------------------------
  Area                                Technology
  ----------------------------------- -----------------------------------
  Application                         MERN-based e-commerce clone (React,
                                      Node.js/Express, MongoDB)

  Containerization                    Docker, Docker Compose

  Web server / reverse proxy          Nginx

  CI/CD                               Jenkins

  Source control                      Git, GitHub

  Cloud                               AWS

  Compute                             Amazon EC2

  Load balancing                      Application Load Balancer (ALB)

  Scaling                             EC2 Auto Scaling Group

  Machine image                       Amazon Machine Image (AMI)

  Launch configuration                EC2 Launch Template
  -----------------------------------------------------------------------

Docker Hub image publishing was considered but intentionally left out of
the final scope. The pipeline builds images on the deployment host.

## Architecture

``` mermaid
flowchart TD
    A[Developer pushes code to GitHub] --> B[GitHub webhook]
    B --> C[Jenkins pipeline on EC2]
    C --> D[Build Docker images]
    D --> E[Docker Compose deployment]
    U[Browser] --> F[AWS Application Load Balancer]
    F --> G[Target Group]
    G --> H[EC2 application instance]
    H --> I[Nginx frontend]
    I --> J[React application]
    I --> K[Node.js / Express API]
    K --> L[MongoDB container]
    M[EC2 Auto Scaling Group] --> G
    N[Launch Template based on AMI] --> M
```

The ALB forwards HTTP traffic on port `80` to the target group. The
target group uses HTTP port `80` and an HTTP `/` health check. The Auto
Scaling Group launches instances from the configured Launch Template and
registers its managed instances with the target group.

**Important architecture note:** During the demonstration, the original
EC2 instance was manually registered in the target group and the
ASG-managed instance was registered by the Auto Scaling Group. Both
targets reached `Healthy`. The original EC2 instance and ASG instances
are separate resources.

## Repository layout

The application repository contains the frontend, backend, and Docker
Compose configuration. The deployment work added container and
web-server configuration.

A representative layout is:

``` text
Flipkart-project/
├── backend/
│   └── ...
├── client/
│   └── ...
├── compose.yml
├── backend/Dockerfile
├── client/Dockerfile
├── client/nginx.conf
└── Jenkinsfile
```

> Confirm the actual Compose filename in the checked-out repository. The
> final Jenkins pipeline was configured to use `compose.yml`. If your
> repository still uses `docker-compose.yml`, update the Jenkinsfile or
> rename the file so both match.

## Application deployment with Docker Compose

The deployment uses three application services:

-   **Frontend:** React application built into static assets and served
    by Nginx.
-   **Backend:** Node.js / Express API.
-   **MongoDB:** Database service used by the backend.

Nginx serves the frontend and forwards API requests under `/api/` to the
backend service on the Docker Compose network. The frontend build uses
relative API paths so the browser sends API requests through the same
public host.

Typical commands (run from the directory containing the Compose file):

``` bash
# Build the application images
docker compose -f compose.yml build

# Start the application in the background
docker compose -f compose.yml up -d

# List running containers
docker compose -f compose.yml ps

# View service logs
docker compose -f compose.yml logs

# Stop the application
docker compose -f compose.yml down
```

If your Compose file is named `docker-compose.yml`, replace
`compose.yml` in these commands.

## Jenkins CI/CD workflow

The Jenkins job is configured to obtain the `Jenkinsfile` from the
GitHub repository. A GitHub webhook sends push events to the Jenkins
webhook endpoint:

``` text
http://<JENKINS_PUBLIC_IP>:8080/github-webhook/
```

The Jenkins job uses the **GitHub hook trigger for GITScm polling**
option.

The pipeline stages used for this project are:

1.  Jenkins checks out the repository.
2.  Docker Compose builds the frontend and backend images.
3.  Docker Compose starts or updates the application containers.
4.  The pipeline checks the running Compose services.
5.  Jenkins reports the build result.

Jenkins and the application were hosted on the same EC2 deployment
machine for this learning project. The Jenkins operating-system user
must have permission to access Docker.

Example verification:

``` bash
sudo -u jenkins docker ps
```

Do not put GitHub tokens, passwords, SSH private keys, or other secrets
directly in the Jenkinsfile or repository. Use Jenkins Credentials for
credentials.

## AWS infrastructure

The AWS resources were created in **Europe (Stockholm), `eu-north-1`**.

### Application Load Balancer

  Setting              Project configuration
  -------------------- ------------------------------------
  Name                 `flipkart-alb`
  Type                 Application Load Balancer
  Scheme               Internet-facing
  IP address type      IPv4
  Listener             HTTP : 80
  Availability Zones   Three selected AZs in `eu-north-1`
  Default action       Forward to `flipkart-tg`

### Target Group

  Setting                 Project configuration
  ----------------------- ------------------------------------------
  Name                    `flipkart-tg`
  Target type             Instances
  Protocol / port         HTTP : 80
  Health-check protocol   HTTP
  Health-check path       `/`
  Success code            `200`
  Demonstrated status     Two registered targets reached `Healthy`

### Security groups

-   The ALB security group `flipkart-alb-sg` permits inbound HTTP on
    port `80` from the internet (`0.0.0.0/0`) for the public
    demonstration.
-   The application EC2 security group permits inbound HTTP on port `80`
    from the ALB security group.
-   SSH access should be restricted to the administrator's trusted IP
    address rather than opened to the entire internet.

### AMI and Launch Template

An AMI named `flipkart-app-ami` was created from the configured
application EC2 instance. A Launch Template named
`flipkart-launch-template` was created from that AMI. The Launch
Template was updated to use the application EC2 security group.

### Auto Scaling Group

  Setting              Project configuration
  -------------------- ------------------------------------
  Name                 `flipkart-asg`
  Launch Template      `flipkart-launch-template`
  Minimum capacity     1
  Desired capacity     1
  Maximum capacity     2
  Availability Zones   Three selected AZs in `eu-north-1`
  Load balancing       Attached to `flipkart-tg`
  Health checks        EC2 and ELB health checks enabled

The ASG was created and its managed instance reached `InService`. The
target group showed two healthy targets during validation: the original
manually registered EC2 and an ASG-managed EC2.

A scale-out test to desired capacity `2` was proposed, but should only
be described as completed if a screenshot or build record confirms that
the ASG launched the additional instance and it became healthy.

## Validation performed

-   Docker images built and application containers started.
-   Flipkart homepage opened through the EC2 public IP.
-   Jenkins pipeline executed.
-   GitHub push webhook successfully triggered Jenkins; an initial run
    exposed a Compose filename mismatch that was corrected in the
    pipeline configuration.
-   ALB became `Active`.
-   Target group health checks passed for both registered targets.
-   Flipkart homepage opened through the ALB DNS name.
-   ASG was created and its managed instance reached `InService`.

Before presenting the project as fully validated, retain evidence of a
successful Jenkins run after the Compose filename correction and, if
claiming automatic scale-out, a successful scale-out event.

## Important limitations and design decisions

This is a demonstration architecture, not a production-ready highly
available deployment.

1.  **Single-host Jenkins:** Jenkins and the application were placed on
    the same EC2 instance to keep the lab simple.
2.  **Limited scaling demonstration:** The ALB and ASG were configured,
    but two healthy targets do not by themselves prove an actual
    scale-out event.
3.  **Database placement:** MongoDB runs as a Compose service. If each
    ASG instance runs its own local MongoDB container and local volume,
    the instances do not share one consistent database. A production
    design should use a managed/shared database such as Amazon
    DocumentDB or MongoDB Atlas, with appropriate network and security
    controls.
4.  **AMI lifecycle:** An AMI captures a machine image, but application
    configuration, container startup behaviour, secrets, and persistent
    data must be designed deliberately for repeatable launches.
5.  **HTTP demonstration:** The ALB listener used HTTP port 80.
    Production deployments should configure HTTPS with an ACM
    certificate and redirect HTTP to HTTPS.
6.  **No Docker Hub publishing:** Pushing images to Docker Hub was
    intentionally skipped. Images were built on the EC2 deployment host.
7.  **No production traffic requirement:** The project was configured
    for a single learner/demo user, not real traffic or load testing.

## Cleanup and cost control

After collecting documentation screenshots, the lab resources were
cleaned up to avoid ongoing charges.

Recommended deletion order:

1.  Delete the Auto Scaling Group and confirm termination of ASG-managed
    instances.
2.  Delete the Application Load Balancer.
3.  Delete the target group after it is no longer associated with the
    ALB.
4.  Delete the Launch Template if it is no longer needed.
5.  Stop or terminate the original EC2 instance depending on whether
    Jenkins and the project environment must be preserved.
6.  Deregister the custom AMI and delete its associated EBS snapshots
    only if they are no longer needed.
7.  Delete project security groups only after confirming no other
    resources use them.

An ALB can incur charges while it exists, even when traffic is minimal.
EBS volumes and snapshots can continue to incur charges after an
instance is stopped or terminated.

## Suggested screenshots for the portfolio

Keep the evidence concise:

1.  `docker ps` showing the application containers.
2.  Flipkart homepage opened through EC2.
3.  Jenkins successful pipeline and console output.
4.  ALB overview showing `Active`.
5.  Target Group showing healthy targets.
6.  Flipkart homepage opened through the ALB DNS name.
7.  Auto Scaling Group overview showing min / desired / max capacity.
8.  ASG instance management showing `InService`.

Do not publish screenshots containing passwords, tokens, private keys,
account IDs, or other sensitive information.

## Interview summary

> I deployed a MERN-based e-commerce application using Docker and Docker
> Compose. I created separate frontend and backend container images,
> used Nginx to serve the frontend and proxy API traffic, and configured
> Jenkins to build and deploy the application. I connected GitHub push
> events to Jenkins using a webhook. On AWS, I hosted the application on
> EC2, created an internet-facing Application Load Balancer with a
> target group and health checks, and configured an Auto Scaling Group
> using an AMI and Launch Template. I verified that the website was
> accessible through the ALB DNS name and that the registered targets
> became healthy. This was a learning deployment; for production I would
> separate CI/CD from application compute and use a shared managed
> database, HTTPS, and stronger operational controls.

## Final project status

-   [x] Dockerized frontend and backend
-   [x] Docker Compose deployment
-   [x] Nginx reverse proxy
-   [x] Jenkins pipeline
-   [x] GitHub webhook configured and trigger observed
-   [x] EC2 application deployment
-   [x] Application Load Balancer
-   [x] Target Group and health checks
-   [x] AMI and Launch Template
-   [x] Auto Scaling Group created and attached to target group
-   [ ] Confirm successful post-fix webhook-triggered Jenkins run
-   [ ] Confirm a scale-out event if claiming scaling was tested
