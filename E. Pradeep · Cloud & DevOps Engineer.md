[E. Pradeep.](#home)

- [About](#about)
- [Work](#work)
- [CI/CD](#cicd)
- [Kubernetes](#kubernetes)
- [Skills](#skills)
- [Experience](#experience)
- [Resume](#resume)
- [Contact](#contact)

[Get in touch →](#contact)

Cloud & DevOps Engineer · AWS · DevSecOps

# Infrastructure that ships itself, securely.

I'm E. Pradeep, a cloud and DevOps engineer in Chennai with seven years in IT across system administration, software testing and production support. I build AWS infrastructure, Terraform modules, Kubernetes platforms and CI/CD pipelines with security checks built in.

[View projects →](#work) [Contact me](#contact)

**7 yrs** IT experience across ops and delivery

**AWS** Solutions Architect, Associate

**EKS** Multi-environment platform

**CI/CD** Jenkins, Trivy, SonarQube, Docker

AWS Terraform Docker Kubernetes Jenkins Trivy Helm ArgoCD Prometheus Linux AWS Terraform Docker Kubernetes Jenkins Trivy Helm ArgoCD Prometheus Linux

About

## Cloud and DevOps, with security built in.

Seven years in IT across system administration, software testing and production support gave me a practical view of what breaks in production. Today I focus on AWS infrastructure, Terraform, Kubernetes and CI/CD automation, and I bring DevSecOps checks into every stage.

Infrastructure as Code Modular, multi-environment Terraform

Container platforms Docker, Kubernetes (EKS, kops), Helm, ArgoCD

Pipelines Jenkins, GitHub, Maven, automated deployment

Security and reliability Trivy, SonarQube, Prometheus, Grafana

Selected work

## Personal projects

Built to practise real DevOps work end to end, from code and containers to cloud deployment.

01

### South Kitch

Cloud-native food ordering platform on AWS EKS.

- Microservices for auth, gateway, menu and order, built with Node.js and Express and backed by MySQL.
- Modular Terraform for networking, EKS, RDS, ECR, security and monitoring across dev, staging and production.
- Restricted public access to the EKS API endpoint, cutting CRITICAL Trivy findings (AWS-0040) from 3 to 0.

EKS Terraform Node.js Trivy S3

[View on GitHub →](https://github.com/pradee6/south-kitch)

02

### CI/CD Pipeline on Kubernetes

An end-to-end pipeline from build to deployment, with quality and security gates.

- Build, code quality analysis and security scanning in one flow.
- SonarQube and Trivy integrated, with the app containerised by Docker.
- Automated deployment to a kops-provisioned Kubernetes cluster.

Jenkins Maven SonarQube OWASP DC kops

03

### 3-Tier Web Application

Apache frontend, Flask API and MySQL, containerised and deployed to Kubernetes.

- Each tier packaged as its own Docker image.
- Deployed to Kubernetes through a Jenkins pipeline.

Docker Kubernetes Jenkins Flask

[View on GitHub →](https://github.com/pradee6/3-tier-project)

04

### AWS for Slow Learners

A YouTube series of hands-on AWS tutorials, one topic per video.

- Windows and Linux EC2 servers, with RDP and PuTTY access.
- Security groups, EBS volumes and snapshots, and S3 storage classes.

EC2 EBS Security Groups S3

CI/CD in motion

## From commit to cluster

Each change moves through the same stages, and a failed check stops the pipeline before it reaches the cluster.

01 **GitHub** Commit

02 **Jenkins** Pipeline starts

03 **Maven** Build

04 **SonarQube** Code quality

05 **Trivy** Security scan

06 **Docker** Image build

07 **Kubernetes** Deploy

Stages used across my projects. Dependency checks with OWASP Dependency-Check run alongside the scans, and Prometheus and Grafana watch the result once it's live.

Kubernetes, explained

## How a Kubernetes cluster works

A visual guide to the parts of a cluster, how they talk to each other, and how a user's request reaches the app running inside it.

1 The cluster

A cluster has a control plane that makes decisions and worker nodes that run your workloads. Each node's kubelet reports back to the API server.

2 Control plane components

The control plane holds the cluster's desired state. Only the API server reads and writes etcd; every other component works through the API server.

3 Worker node components

Each worker node runs the kubelet, kube-proxy and a container runtime. The runtime starts the containers inside each Pod.

4 Workloads

You describe what should run, and Kubernetes keeps it running. Pick the workload type that matches the app.

**Pod** The smallest deployable unit: one or more containers that share network and storage.

**Multiple containers** Helper containers, such as log agents, run beside the main app in the same Pod.

**Deployment** Manages stateless apps and handles rolling updates and rollbacks.

**ReplicaSet** Keeps a fixed number of identical Pods running.

**StatefulSet** Gives Pods stable names and storage, for databases and similar apps.

**DaemonSet** Runs one Pod on every node, for agents such as monitoring.

**Job** Runs a task until it completes successfully.

**CronJob** Creates Jobs on a schedule, like a cron task.

5 Networking and live user traffic

A user's request enters through the Ingress, passes through the Ingress controller and a Service, and lands on one of the Pods behind it.

Requests served **18,982**

Active visitors **76**

The counters are simulated for illustration. Real visitor numbers need an analytics tool.

**ClusterIP** A virtual IP that is reachable only inside the cluster. It is the default.

**NodePort** Opens a port on every node so traffic can reach the Service.

**LoadBalancer** Asks the cloud provider for an external load balancer.

**Ingress** HTTP and HTTPS routing rules based on host and path.

**Ingress Controller** The component that reads Ingress rules and routes traffic.

**CoreDNS** Cluster DNS, so Services can be found by name.

**CNI plugin** Gives each Pod an IP address and sets up pod networking.

**Pod and Service traffic** Pod-to-Pod and Service-to-Pod communication inside the cluster.

6 Storage

A Pod asks for storage with a claim. A StorageClass tells the CSI driver to create an EBS volume, which becomes the Persistent Volume.

7 Configuration and security

Settings and secrets stay outside the container image, and access rules decide who and what can change the cluster.

**ConfigMaps** Non-secret settings injected into Pods.

**Secrets** Sensitive values such as passwords and API keys.

**Service Accounts** Identities that Pods use when they call the API.

**RBAC** Roles and RoleBindings define who can do what.

**Network Policies** Control which Pods are allowed to talk to each other.

**Namespaces** Split one cluster into separate, isolated groups.

**Admission Controllers** Check or change requests before they are saved.

8 Autoscaling and monitoring

Metrics show the load. The HPA adds Pods as load rises, the Cluster Autoscaler adds nodes when Pods no longer fit, and Prometheus and Grafana show what happens.

Metrics Server *→* HPA: more Pods *→* Cluster Autoscaler: more nodes

Prometheus *→* Grafana dashboards

**HPA** Horizontal Pod Autoscaler: changes the number of Pods based on metrics.

**VPA** Vertical Pod Autoscaler: adjusts CPU and memory requests for Pods.

**Cluster Autoscaler** Adds or removes worker nodes as the cluster needs them.

**Metrics Server** Supplies live CPU and memory metrics to the autoscalers.

**Prometheus** Collects and stores metrics from the cluster and apps.

**Grafana** Turns Prometheus data into dashboards and alerts.

Skills

## What I work with

Tools I've used in production support, personal projects and day-to-day operations.

### Cloud

- AWS: EC2, VPC, IAM, S3, RDS, EKS
- ECR, ELB, Auto Scaling, Route 53
- CloudFront, CloudWatch

### Infrastructure as Code

- Terraform (modular, multi-environment)
- Ansible
- Python, Bash, YAML

### Containers

- Docker
- Kubernetes (EKS, kops)
- Helm, ArgoCD

### CI/CD

- Jenkins, Maven
- Git, GitHub
- Automated build, test and deploy

### DevSecOps and Monitoring

- Trivy, SonarQube, OWASP Dependency-Check
- Prometheus, Grafana, CloudWatch
- IAM least privilege

### Systems and Applications

- Linux administration, Windows Server, VMware
- Nginx, Apache Tomcat, DNS, VPC design
- Node.js, Express, REST APIs, MySQL

Experience

## Where I've worked

From system administration to cloud and DevOps engineering.

APR 2026 – SEP 2026

### System Engineer – Cloud & DevOps

The Zigma Technologies India Pvt. Ltd. · Chennai

- Provisioned and supported AWS infrastructure (VPC, EC2, S3, RDS) with IAM least-privilege practices.
- Built and maintained Jenkins and GitHub-based CI/CD workflows for build, test and deployment.
- Monitored system and application health with Prometheus and Grafana, and investigated incidents.
- Supported Linux environments and worked with development teams in an Agile model.

JAN 2023 – MAR 2026

### Software Analyst

IND Innovation Pvt. Ltd. · Chennai

- On the Tamil Nadu Ease of Doing Business (TNEoDB) project, gathered requirements and prepared SRS, FRS and user manuals.
- Supported end-to-end testing, UAT coordination and production issue resolution.
- Investigated defects, coordinated fixes with engineering teams and supported helpdesk and production operations.

APR 2021 – DEC 2022

### QA Analyst

APM Terminals Pvt. Ltd. (Maersk Group) · Chennai

- Ran functional and regression testing of a Terminal Operating System against defined business workflows.
- Logged, tracked and retested defects, and prepared test reports.

SEP 2019 – FEB 2021

### System Administrator

APM Terminals Pvt. Ltd. (Maersk Group) · Chennai

- Automated routine server maintenance and backups with Bash and Python scripts.
- Supported VMware infrastructure, cluster migrations, performance monitoring and OS security patching.
- Administered Linux servers and provided basic network support.

#### MBA, Operations Research

Tamil Nadu Open University · 2023

#### Bachelor of Computer Applications (BCA)

University of Madras · 2019

AWS Certified Solutions Architect – Associate Amazon Web Services · valid through Jul 2028

AWS Cloud and DevOps Training Green Technology, Chennai

AI-DevOps Foundational Certification Cloud, DevOps and Kubernetes · NSDC

Resume

## My resume

Career history, skills, projects and certifications on one page.

[View resume →](E_Pradeep_AWS_DevOps_Resume.pdf) [Download PDF ↓](E_Pradeep_AWS_DevOps_Resume.pdf)

View opens the PDF in a new tab. If Download doesn't save the file in your browser, open the PDF and use its save option.

Contact

## Let's build something reliable together.

Open to Junior DevOps, AWS DevOps and Cloud Engineer roles, and to collaborating on automation and infrastructure projects.

[Email pradeepmathew115@gmail.com](mailto:pradeepmathew115@gmail.com) Phone +91 9940368943 [LinkedIn linkedin.com/in/pradeepe1](https://linkedin.com/in/pradeepe1) [GitHub github.com/pradee6](https://github.com/pradee6)

© 2026 E. Pradeep · Chennai, India · +91 9940368943 Built with plain HTML, CSS and SVG