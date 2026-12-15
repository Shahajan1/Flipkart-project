<div align="center">

# Flipkart Clone — DevOps Deployment Project

**End-to-end containerization, CI/CD automation, and AWS deployment of a MERN-based e-commerce application.**

A hands-on DevOps portfolio project using 

<p align="center">
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker_Compose-Container_Orchestration-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/Nginx-Web_Server-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/AWS-Cloud-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Amazon_EC2-Compute-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white" alt="Amazon EC2" />
  <img src="https://img.shields.io/badge/Application_Load_Balancer-Traffic_Distribution-FF9900?style=for-the-badge&logo=awselasticloadbalancing&logoColor=white" alt="Application Load Balancer" />
  <img src="https://img.shields.io/badge/EC2_Auto_Scaling-Scalability-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="EC2 Auto Scaling" />
</p>

</div>

---

## Table of contents

- [Project overview]
- [Project objectives]
- [Technology stack]
- [Architecture]
- [How the deployment works]
- [Run the application with Docker Compose]
- [Jenkins CI/CD pipeline]
- [AWS infrastructure]
- [Validation and evidence]
- [Security considerations]
- [Known limitations and future improvements]
- [Project completion checklist]

---

## 🚀 Project overview

This project demonstrates the deployment of a **Flipkart-style MERN e-commerce application** using a practical DevOps workflow. The frontend and backend are containerized with Docker, and Docker Compose is used to run the application services together. Nginx serves the frontend and acts as a reverse proxy for backend API requests.

A Jenkins pipeline automates the build and deployment process. GitHub push events are connected to Jenkins through a webhook. The application is hosted on Amazon EC2 and exposed to users through an internet-facing AWS Application Load Balancer (ALB). An EC2 Auto Scaling Group (ASG), backed by an Amazon Machine Image (AMI) and Launch Template, is also configured and attached to the target group.

### Project details

| Item | Configuration |
|---|---|
| Project type | Learning and portfolio demonstration |
| Application | Flipkart-style MERN stack clone |
| AWS Region | Europe (Stockholm) — `eu-north-1` |
| Deployment platform | Amazon EC2 |
| Container runtime | Docker |
| Container orchestration | Docker Compose |
| CI/CD tool | Jenkins |
| Web server / reverse proxy | Nginx |
| Traffic management | Application Load Balancer |
| Scaling configuration | EC2 Auto Scaling Group |

> **Scope note:** Docker Hub image publishing was considered but intentionally excluded. The Jenkins pipeline builds the application images on the deployment host.

---

## 🎯 Project objectives

The main objectives of this project were to:

- Containerize the frontend and backend using Docker.
- Run the application services using Docker Compose.
- Configure Nginx to serve the frontend and proxy API requests to the backend.
- Create a Jenkins pipeline to build and deploy the application.
- Configure a GitHub webhook to trigger Jenkins after repository pushes.
- Host the application on an Amazon EC2 instance.
- Route public HTTP traffic through an AWS Application Load Balancer.
- Create an EC2 Auto Scaling Group using an AMI and Launch Template.
- Attach the Auto Scaling Group to the ALB target group and validate target health.

---

## 🧰 Technology stack

| Category | Tools and services |
|---|---|
| Application | React, Node.js, Express, MongoDB |
| Containerization | Docker, Docker Compose |
| Web server / reverse proxy | Nginx |
| CI/CD | Jenkins |
| Source control | Git, GitHub |
| Cloud platform | Amazon Web Services (AWS) |
| Compute | Amazon EC2 |
| Load balancing | Application Load Balancer (ALB) |
| Scaling | EC2 Auto Scaling Group |
| Machine image | Amazon Machine Image (AMI) |
| Instance configuration | EC2 Launch Template |

---

## 🏗️ Architecture

The workflow connects source control, CI/CD automation, container deployment, and AWS traffic management.

```mermaid
flowchart TD
    Dev[Developer] -->|Push code| GitHub[GitHub Repository]
    GitHub -->|Webhook event| Jenkins[Jenkins on EC2]
    Jenkins -->|Checkout source| Repo[Application source]
    Repo --> Build[Build Docker images]
    Build --> Compose[Docker Compose deployment]

    User[End user / Browser] -->|HTTP :80| ALB[AWS Application Load Balancer]
    ALB --> TG[Target Group]
    TG --> EC2[EC2 application instance]

    subgraph Application host
        EC2 --> Nginx[Nginx frontend / reverse proxy]
        Nginx --> React[React frontend]
        Nginx --> API[Node.js / Express API]
        API --> MongoDB[MongoDB container]
    end

    LT[AMI-based Launch Template] --> ASG[EC2 Auto Scaling Group]
    ASG --> TG
```

### Request flow

1. A developer pushes a code change to GitHub.
2. GitHub sends a webhook event to Jenkins.
3. Jenkins checks out the repository and runs the pipeline.
4. The pipeline builds the Docker images and deploys the services with Docker Compose.
5. A user opens the application using the ALB DNS name.
6. The ALB forwards the HTTP request to a healthy EC2 target.
7. Nginx serves the React frontend and forwards `/api/` requests to the Node.js / Express backend.
8. The backend communicates with the MongoDB container.

### AWS traffic configuration

- The ALB listens on HTTP port `80`.
- The ALB forwards requests to the `flipkart-tg` target group.
- The target group uses HTTP port `80`.
- The target group's health-check path is `/`.
- The Auto Scaling Group uses the configured Launch Template and is attached to the target group.

> **Important:** During the demonstration, the original EC2 instance was registered manually in the target group, while the Auto Scaling Group registered its own managed instance. These are separate EC2 resources. Both targets reached the `Healthy` state during validation.

---


## ⚙️ How the deployment works

### 1. Containerized application services

The application runs as three Docker Compose services:

| Service | Responsibility |
|---|---|
| Frontend | React application built into static assets and served by Nginx |
| Backend | Node.js / Express API |
| MongoDB | Database service used by the backend |

Nginx serves the frontend and forwards API requests under `/api/` to the backend service over the Docker Compose network. The frontend uses relative API paths so that browser requests go through the same public host.

### 2. Docker Compose deployment

Run the following commands from the directory containing `compose.yml`.

```bash
# Build the application images
docker compose -f compose.yml build

# Start the application in the background
docker compose -f compose.yml up -d

# List running containers
docker compose -f compose.yml ps

# View service logs
docker compose -f compose.yml logs

# Stop and remove the application containers and network
docker compose -f compose.yml down
```

If the Compose file is named `docker-compose.yml`, replace `compose.yml` in the commands.

---

## 🔄 Jenkins CI/CD pipeline

Jenkins is configured to retrieve the `Jenkinsfile` from the GitHub repository and automate application deployment.

### GitHub webhook

A GitHub webhook sends push events to the Jenkins webhook endpoint:

```text
http://<JENKINS_PUBLIC_IP>:8080/github-webhook/
```

The Jenkins job uses the **GitHub hook trigger for GITScm polling** option.

### Pipeline workflow

The pipeline follows these stages:

1. **Checkout:** Jenkins retrieves the latest source code from GitHub.
2. **Build:** Docker Compose builds the frontend and backend images.
3. **Deploy:** Docker Compose starts or updates the application containers.
4. **Verify:** The pipeline checks the running Compose services.
5. **Result:** Jenkins reports the build outcome.

### Jenkins and Docker permissions

Jenkins and the application were hosted on the same EC2 deployment machine for this learning project. The Jenkins operating-system user must have permission to access Docker.

Example permission check:

```bash
sudo -u jenkins docker ps
```

If Jenkins cannot execute Docker commands, review the Docker socket permissions and the Jenkins user's group membership. Apply permission changes carefully and restart the relevant service or session as required.

> **Credentials:** Never commit GitHub tokens, passwords, SSH private keys, or other secrets to the repository or Jenkinsfile. Store credentials in Jenkins Credentials and reference them securely from the pipeline.

---

## ☁️ AWS infrastructure

The AWS resources for this deployment were created in **Europe (Stockholm), `eu-north-1`**.

### 1. Application Load Balancer

| Setting | Project configuration |
|---|---|
| Name | `flipkart-alb` |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| Listener | HTTP : `80` |
| Availability Zones | Three selected AZs in `eu-north-1` |
| Default action | Forward to `flipkart-tg` |

### 2. Target Group

| Setting | Project configuration |
|---|---|
| Name | `flipkart-tg` |
| Target type | Instances |
| Protocol / port | HTTP : `80` |
| Health-check protocol | HTTP |
| Health-check path | `/` |
| Success code | `200` |
| Demonstrated status | Two registered targets reached `Healthy` |

### 3. Security groups

The project used separate security groups for the public load balancer and the application instances.

- **ALB security group — `flipkart-alb-sg`:** Allows inbound HTTP traffic on port `80` from `0.0.0.0/0` for the public demonstration.
- **Application EC2 security group:** Allows inbound HTTP traffic on port `80` from the ALB security group.
- **SSH access:** Should be restricted to the administrator's trusted IP address rather than exposed to the entire internet.

### 4. AMI and Launch Template

An AMI named `flipkart-app-ami` was created from the configured application EC2 instance.

A Launch Template named `flipkart-launch-template` was then created using that AMI. The Launch Template was updated to use the application EC2 security group.

### 5. Auto Scaling Group

| Setting | Project configuration |
|---|---|
| Name | `flipkart-asg` |
| Launch Template | `flipkart-launch-template` |
| Minimum capacity | `1` |
| Desired capacity | `1` |
| Maximum capacity | `2` |
| Availability Zones | Three selected AZs in `eu-north-1` |
| Load balancing | Attached to `flipkart-tg` |
| Health checks | EC2 and ELB health checks enabled |

The Auto Scaling Group was created and its managed instance reached `InService`. During validation, the target group showed two healthy targets: the original manually registered EC2 instance and an ASG-managed EC2 instance.

> **Scaling validation:** A scale-out test to desired capacity `2` was proposed. Do not claim that scale-out was successfully tested unless you have evidence that the ASG launched the additional instance and that it became healthy.

---

## ✅ Validation and evidence

The following outcomes were observed during the project:

| Validation item | Observed result |
|---|---|
| Docker image build and container startup | Completed |
| Application homepage through EC2 public IP | Accessible |
| Jenkins pipeline execution | Executed |
| GitHub push webhook | Trigger observed |
| Compose filename mismatch | Identified and corrected in pipeline configuration |
| Application Load Balancer | `Active` |
| Target group health checks | Both registered targets reached `Healthy` |
| Application homepage through ALB DNS name | Accessible |
| Auto Scaling Group creation | Completed |
| ASG-managed instance | Reached `InService` |

Before presenting the project as fully validated, retain evidence of a successful Jenkins run after the Compose filename correction. If you describe automatic scale-out as tested, also retain evidence of the successful scale-out event.


---

## 🔐 Security considerations

This project is a learning deployment. Before adapting the architecture for a real application, address the following:

- Use HTTPS on the ALB with an AWS Certificate Manager (ACM) certificate.
- Redirect HTTP requests to HTTPS.
- Restrict SSH access to trusted administrator IP addresses.
- Keep application instances accessible through the ALB security group rather than opening application ports to the internet.
- Store credentials and secrets in a secure secrets-management solution; do not commit them to Git.
- Review IAM permissions and follow least-privilege access.
- Protect Jenkins with appropriate authentication, authorization, and network restrictions.
- Avoid exposing the Jenkins UI publicly without suitable access controls.

---

## 🧭 Known limitations and future improvements

This architecture demonstrates important DevOps concepts, but it is **not a production-ready highly available deployment**.

| Area | Current project design | Possible improvement |
|---|---|---|
| Jenkins hosting | Jenkins and the application share one EC2 host | Separate CI/CD infrastructure from application compute |
| Application scaling | ASG and ALB configured; scale-out requires separate proof | Validate scaling behaviour and use repeatable instance bootstrapping |
| Database | MongoDB runs as a Compose service | Use a shared managed database such as MongoDB Atlas or Amazon DocumentDB, after checking compatibility and requirements |
| Database persistence | Local container storage may differ between EC2 instances | Design shared, durable, backed-up database storage |
| Instance configuration | AMI and Launch Template used | Automate provisioning and application startup for repeatable launches |
| Transport security | ALB uses HTTP port `80` | Configure HTTPS using ACM |
| Image distribution | Images are built on the deployment host | Add a container registry such as Amazon ECR if appropriate |
| Operations | Demonstration-level validation | Add monitoring, centralized logs, alerts, backups, and load testing |

### Important database consideration

If each Auto Scaling Group instance runs its own MongoDB container with its own local volume, those instances do **not** share one consistent database. A user request routed to different instances could interact with different database contents.

For a production design, use a shared database service and configure network access, credentials, backups, and availability appropriately.

### Important AMI consideration

An AMI captures a machine image, but repeatable deployments still require deliberate handling of:

- Application configuration.
- Container startup behaviour.
- Secrets and environment-specific settings.
- Persistent application data.
- Updates to the application image and Launch Template.

---

## 📌 Project completion checklist

### Application and containers

- [x] Frontend and backend containerized.
- [x] Docker Compose deployment configured.
- [x] Nginx reverse proxy configured.
- [x] Application homepage accessible through EC2.

### CI/CD

- [x] Jenkins pipeline created and executed.
- [x] GitHub webhook configured and trigger observed.
- [ ] Successful webhook-triggered Jenkins run confirmed after the Compose filename correction.

### AWS deployment

- [x] EC2 application deployment.
- [x] Application Load Balancer created.
- [x] Target Group and health checks configured.
- [x] AMI created.
- [x] Launch Template created.
- [x] Auto Scaling Group created and attached to the target group.
- [x] ASG-managed instance reached `InService`.
- [ ] Successful scale-out event confirmed, if claiming that scaling was tested.

---
## 👨‍💻 Author

**Shahajan Shaikh**

DevOps & AWS Cloud Enthusiast

- GitHub: [Shahajan1](https://github.com/Shahajan1)
- LinkedIn: [Shahajan Shaikh](https://www.linkedin.com/in/shahajanshaikh/)

---

⭐ If you find this project useful, feel free to explore the repository!

