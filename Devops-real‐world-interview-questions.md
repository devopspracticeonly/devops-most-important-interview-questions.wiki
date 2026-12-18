### Your DevOps Interview Questions – Last 30 Days

Period: 18 November – 18 December 2026

I have consolidated the interview questions from your previous live interview conversations, including technical rounds, production troubleshooting scenarios and HR rounds.

Unlike the previous 200-question list, this list focuses on questions you actually encountered in your interviews. I have removed repeated questions and organized them topic-wise. Some questions have been reconstructed from incomplete interview transcripts, so this is not a guaranteed complete or verbatim record.

### 1\. Introduction and Project Experience

* Tell me about yourself.

* Explain your current project architecture.

* What are your day-to-day responsibilities?

* What activities did you perform during your tenure at TCS?

* What DevOps tools are you using in your project?

* How is your team structured?

* How are tickets assigned to team members?

* How do you coordinate with stakeholders and cross-functional teams?

* Explain your Kubernetes production environment.

* How many Kubernetes clusters are you managing?

* How many worker nodes and pods are running in your environment?

* How many AWS accounts and EC2 instances are you managing?

* What is the most challenging production issue you have resolved?

* Which best practices from your previous company would you implement in our organization?

### 2\. Linux Administration

* How do you troubleshoot high CPU utilization on a Linux server?

* What will you do if CPU utilization exceeds 85%?

* How do you troubleshoot high memory utilization?

* How do you identify which process is consuming more resources?

* How do you troubleshoot a disk-full issue?

* How do you identify and clean unnecessary files?

* How do you troubleshoot a service that fails after a server reboot?

* How do you check Linux application and system logs?

* How do you manage Linux file permissions?

* How do you troubleshoot SSH connectivity issues?

### 3\. Networking

* Explain the TCP three-way handshake.

* How does a TLS handshake work?

* How do you troubleshoot a TCP connection timeout?

* How do you identify whether an issue is related to networking or the application?

* How does communication happen between two private subnets?

* How do you establish connectivity between two VPCs?

* What is the difference between public and private subnets?

* What is the difference between Security Groups and NACLs?

* How do you allow SSH access from an employee's home IP address?

* How do you identify the cause of a network outage?

* How does an application communicate through an API Gateway?

* What is your understanding of Apigee?

### 4\. AWS Cloud

* How do you access an EC2 instance if its SSH private key is lost?

* How do you access an EC2 instance using Systems Manager?

* How do you troubleshoot an EC2 instance that is not reachable?

* What is RDS Multi-AZ?

* How does RDS failover work?

* How do you troubleshoot sudden EC2 cost increases?

* How do you clean up storage on an EC2 instance?

* How do you pull an ECR image from a private subnet?

* How does an EC2 instance communicate with an EKS pod?

* How do you design highly available AWS infrastructure?

* How do you implement disaster recovery in AWS?

* How do you manage infrastructure across multiple AWS accounts?

* Which AWS services have you worked on?

### 5\. AWS IAM and Security

* How do you rotate IAM access keys?

* How do you identify who modified a Security Group?

* How do you audit firewall changes using CloudTrail?

* How do you restrict IAM access based on an IP address?

* How do you securely provide AWS permissions to EKS pods?

* What is IAM Roles for Service Accounts (IRSA)?

* How do you manage application secrets securely?

* How do you identify and resolve IAM-related vulnerabilities?

### 6\. Docker

* How do you write a Dockerfile for a Java application?

* Explain a multi-stage Dockerfile.

* What is the difference between CMD and ENTRYPOINT?

* Where do you push your Docker images?

* How do you scan Docker images for vulnerabilities?

* How do you run a container as a non-root user?

* How do you manage secure container base images?

* How do you troubleshoot container-related application issues?

### 7\. Kubernetes Fundamentals

* Explain Kubernetes architecture.

* What is the difference between ClusterIP, NodePort and LoadBalancer?

* What are Kubernetes namespaces?

* What is the difference between liveness and readiness probes?

* What is a startup probe?

* What happens when a readiness probe fails?

* What happens when a liveness probe fails?

* How do you configure minimum and maximum replicas?

* How do you configure Horizontal Pod Autoscaling?

* How do you manage persistent volumes?

* What happens when a container exceeds its memory limit?

* How do you run Kubernetes workloads as non-root users?

* How do you ensure high availability for Kubernetes workloads and jobs?

* From where does an EKS pod receive its IP address?

### 8\. Advanced Kubernetes Troubleshooting

* An application is not stable in Kubernetes. What will you check first?

* Pods are running, but the application is not accessible. How do you troubleshoot?

* Argo CD shows Synced, but the application is not accessible through ALB. What will you check?

* How do you troubleshoot Kubernetes Ingress?

* Which commands do you use to troubleshoot Ingress-related issues?

* How do you troubleshoot pod IP exhaustion in EKS?

* How do you troubleshoot application deployment failures?

* How do you safely roll back a failed Kubernetes deployment?

* How do you troubleshoot service-to-pod connectivity?

* How do you identify whether a Kubernetes application issue is related to networking, configuration or application code?

### 9\. Kubernetes NetworkPolicy

* What is Kubernetes NetworkPolicy?

* How do you restrict communication between pods?

* How do you allow communication from the development namespace to the production namespace?

* How do you restrict direct communication between particular microservices?

* How do you troubleshoot NetworkPolicy-related connectivity issues?

Actual scenario discussed:

Allow A → B → C → D, but block direct communication from A to C and D.

How would you implement this using Kubernetes NetworkPolicy?

### 10\. Terraform

* Explain Terraform modules.

* How do you create reusable Terraform modules?

* What is the most complex Terraform module you have created?

* How do you manage Terraform state?

* What happens if the Terraform state file is lost?

* How does Terraform state locking work?

* How do you resolve Terraform state lock issues?

* How do you roll back Terraform infrastructure changes?

* How do you manage secrets using Terraform?

* How do you control who can execute Terraform apply?

* How do you implement manual approval before Terraform apply?

* What is the difference between Terraform modules and workspaces?

* How do you manage Terraform across multiple environments?

* What happens if someone manually changes infrastructure created by Terraform?

* How do you enforce a policy that resources should not be created directly in the root module?

### 11\. Jenkins and CI/CD

* Explain your end-to-end CI/CD pipeline.

* Which stages have you implemented in your Jenkins pipeline?

* How do you build and push Docker images to ECR?

* How do you trigger Jenkins pipelines automatically?

* How do you integrate Jenkins with Kubernetes?

* How do you integrate Jenkins with Terraform?

* How do you implement security scanning in CI/CD?

* How do you handle failed deployments?

* How do you implement production deployment approvals?

* How do you manage deployments during a holiday change freeze?

* How do you integrate Jenkins and Argo CD?

* How do you implement rollback in your CI/CD pipeline?

### 12\. Git and GitHub Actions

* Which Git branching strategy do you follow?

* How do you manage feature, development and production branches?

* How do you trigger GitHub Actions when code is pushed?

* How do you trigger a pipeline when a pull request is merged?

* How do you schedule GitHub Actions using cron?

* Write a GitHub Actions workflow trigger.

* How do you configure triggers for feature branches?

* How do you configure branch patterns and filters?

* What security vulnerabilities can exist in GitHub Actions workflows?

* How do you secure GitHub Actions runners?

* How do you implement pull request approvals?

### 13\. Argo CD and GitOps

* What is Argo CD?

* Why do we use Argo CD?

* How does Argo CD work internally?

* What is the difference between Jenkins and Argo CD?

* Explain the GitOps deployment workflow.

* What does Synced status mean in Argo CD?

* What does Degraded status mean in Argo CD?

* How do you troubleshoot an application showing Degraded status?

* How do you manage deployments across multiple Kubernetes clusters?

* How do you perform rollback using Argo CD?

* If Jenkins successfully pushes an image to ECR and Argo CD shows Synced, but the application is inaccessible through ALB, how will you troubleshoot?

### 14\. Helm

* What is Helm?

* What is the difference between Helm and Docker?

* Explain the Helm chart folder structure.

* What is the purpose of `Chart.yaml`?

* What is the purpose of `values.yaml`?

* What is the purpose of `_helpers.tpl`?

* How do you manage environment-specific Helm configurations?

* How do you troubleshoot a failed Helm upgrade?

* How do you roll back a Helm deployment?

### 15\. Red Hat OpenShift

* What is your experience with OpenShift?

* What is the difference between OpenShift and Kubernetes?

* How do you manage OpenShift clusters?

* What are Operators in OpenShift?

* How do you troubleshoot degraded ClusterOperators?

* How do you troubleshoot a degraded Ingress Operator?

* What commands do you use to check OpenShift cluster health?

* How does cluster provisioning differ between EKS, OpenShift and on-premises Kubernetes?

* How do you manage different Kubernetes distributions in an enterprise environment?

### 16\. Azure and GCP

* What is your experience with Azure?

* What is your experience with GCP?

* Have you worked on AKS?

* What is the difference between AKS and EKS?

* How do you manage cloud infrastructure in GCP?

* How do you troubleshoot networking and connectivity issues in GCP?

* How do you manage different cloud platforms in an enterprise environment?

### 17\. Monitoring and Observability

* Which monitoring tools have you used in your project?

* What are the four golden signals of monitoring?

* How do you monitor Kubernetes clusters?

* How do you monitor EC2 instances?

* How do you monitor application performance using Prometheus?

* How do you identify the exact duration of an application outage using Prometheus?

* What will you check if a Grafana dashboard is not showing any data?

* How do you monitor application availability?

* How do you identify the root cause of an application outage?

* How do you monitor production applications using centralized logging tools?

### 18\. DevSecOps and Vulnerability Management

* Which vulnerability scanning tools have you used?

* How do you use Trivy in a CI/CD pipeline?

* How do you handle vulnerabilities identified in Docker images?

* How do you resolve IAM-related security vulnerabilities?

* How do you secure CI/CD pipelines?

* How do you manage secure container images such as Chainguard images?

* How do you ensure Kubernetes containers run as non-root users?

* How do you protect production infrastructure from unauthorized changes?

### 19\. Python and Bash Scripting

* How comfortable are you with Python scripting?

* How comfortable are you with Bash scripting?

* How have you used Python in your day-to-day activities?

* What infrastructure automation have you implemented using Python?

* Write a Python script to identify failed Kubernetes pods.

* How do you use scripting to reduce manual operational activities?

### 20\. SRE and Production Incident Management

* Explain your production support responsibilities.

* How do you handle a P1 production incident?

* What is the first action you take when a production alert is triggered?

* How do you identify the root cause of an incident?

* How do you troubleshoot an unstable production application?

* How do you communicate with stakeholders during a production incident?

* How do you coordinate with application and infrastructure teams?

* Explain a challenging incident that took significant time to resolve.

* How do you restore an application after a failed deployment?

* How do you manage disaster recovery?

* How do you handle production changes during a holiday freeze?

* How do you ensure high availability of business-critical applications?

### 21\. AI and DevOps

* Have you implemented AI with existing DevOps tools?

* What AI-related certifications have you completed?

* What did you learn from your Claude certification?

* How have you used AI in your day-to-day activities?

* How can AI help automate DevOps and production support activities?

### 22\. HR and Managerial Round

* Tell me about yourself.

* Explain your day-to-day activities in your previous organization.

* Why are you looking for a job change?

* What is your current CTC?

* What is your expected CTC?

* What is your notice period?

* When can you join?

* Explain a challenging situation that required significant time and effort.

* How do you collaborate with stakeholders?

* How do you work with cross-functional teams?

* Which best practices from your previous organization would you bring to our company?

* What Agile methodology have you followed?

* What is SAFe Agile?

* How do you manage your daily work and priorities?

* Where do you see yourself in the next two years?

* Which professional certifications have you completed?

* Do you have any questions for us?

### Your most frequently repeated interview topics

Based on the available interview history, these are the areas that appear repeatedly. The priority is qualitative rather than an exact frequency count.

1. Kubernetes and troubleshooting

Very high

2. Terraform

Very high

3. AWS infrastructure

Very high

4. CI/CD pipelines

Very high

5. Production incident management

Very high

6. Linux and networking

Very high

7. Argo CD and GitOps

High

8. Monitoring and observability

High

9. OpenShift

High

10. Helm

High

11. IAM and DevSecOps

High

12. Python and Bash

High

### Top 10 production scenarios you should practise again

| Priority | Production scenario                                      |
| -------- | -------------------------------------------------------- |
| 1        | Argo CD Synced but application inaccessible through ALB  |
| 2        | Terraform state file lost or locked                      |
| 3        | Kubernetes pods running but application unavailable      |
| 4        | EC2 SSH private key lost                                 |
| 5        | OpenShift ClusterOperator degraded                       |
| 6        | Grafana dashboard showing no data                        |
| 7        | Linux CPU utilization above 85%                          |
| 8        | Helm upgrade failed in production                        |
| 9        | EKS pod IP exhaustion                                    |
| 10       | Kubernetes microservice connectivity using NetworkPolicy |

Your main preparation focus should be scenario-based troubleshooting rather than basic definitions. Your recent interviews repeatedly covered infrastructure failures, Kubernetes connectivity, deployment automation, Terraform state management and production support.

I have excluded clearly identified mock interviews and generic practice question banks wherever possible. Some older interview transcripts were incomplete or unavailable, so a few questions may be missing.
