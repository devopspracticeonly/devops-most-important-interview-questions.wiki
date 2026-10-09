# DevOps Interview Questions — Easy Answers

Short, simple, real-time project answers you can speak directly in an interview.

## 1. Write a real-time Jenkinsfile for Terraform

groovy

```
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/user/terraform.git'
            }
        }

        stage('Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Validate') {
            steps {
                sh 'terraform validate'
            }
        }

        stage('Plan') {
            steps {
                sh 'terraform plan -out=tfplan'
            }
        }

        stage('Approval') {
            steps {
                input 'Approve deployment?'
            }
        }

        stage('Apply') {
            steps {
                sh 'terraform apply -auto-approve tfplan'
            }
        }
    }
}
```

Explanation: Jenkins downloads the code, initializes Terraform, checks the code, creates a plan, waits for approval, and applies the changes to AWS.

## 2. How would you set up a 3-tier architecture?

Answer:

* Web tier: Application Load Balancer receives user requests.

* Application tier: EC2 instances or EKS pods run the application in private subnets.

* Database tier: RDS runs in private database subnets.

* Use a VPC with public and private subnets across two Availability Zones.

* Configure Security Groups to allow only required traffic between tiers.

* Use Auto Scaling, monitoring, and backups for reliability.

Example: Users access the website through the load balancer, the application processes requests, and RDS stores the data.

## 3. What real-time issues have you faced?

Answer:

* High CPU: Checked CloudWatch metrics and identified the process causing high CPU.

* Pod failure: Checked pod logs and events, then fixed the configuration or resource issue.

* Pipeline failure: Checked Jenkins logs and fixed the script, credentials, or build issue.

* HTTP 503 error: Checked pod health, service endpoints, and load balancer targets.

* Terraform failure: Checked the error message, state, and resource configuration before retrying.

## 4. What is the biggest challenge you faced in your career?

Answer:

“One major challenge was troubleshooting a production deployment failure. I checked the Jenkins logs, Kubernetes pod status, and application logs to find the root cause. After identifying the issue, I fixed it, verified the application, and monitored it after recovery. This improved my troubleshooting skills and taught me the importance of proper monitoring.”

Tip: Use a real incident from your experience and explain what you personally did.

## 5. How would you design a Terraform module?

Answer:

* Create a separate folder for each reusable module, such as VPC, EC2, or security groups.

* Use `main.tf` for resources, `variables.tf` for inputs, and `outputs.tf` for results.

* Keep environment-specific values in separate `.tfvars` files.

* Call the modules from the root configuration.

* Store Terraform state remotely in S3 and use state locking supported by the chosen backend.

Example structure:

```
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   ├── vpc/
│   ├── ec2/
│   └── security-group/
└── environments/
    ├── dev.tfvars
    └── prod.tfvars
```

Benefit: We can reuse the same code across Dev, Test, and Production.

## 6. Explain the end-to-end process of creating a Kubernetes pod

Answer:

1. Developer applies a Pod or Deployment YAML file.

2. The request goes to the Kubernetes API server.

3. The API server validates the request and saves the desired state in etcd.

4. The scheduler selects a suitable worker node.

5. The kubelet on that node asks the container runtime to pull the image and start the container.

6. Kubernetes checks the pod's health using probes, if configured.

7. The Service sends traffic to eligible pods.

Remember: The API server accepts the request, the scheduler selects the node, and the kubelet starts the container.

## 7. Kubernetes 503, 504, and 404 errors

### 503 — Service Unavailable

Meaning: The application service cannot handle the request.

Common causes: No healthy pods, zero ready endpoints, failing health checks.

How to fix: Check pod status, logs, Service selectors, endpoints, and ingress or load balancer health.

### 504 — Gateway Timeout

Meaning: A gateway or proxy did not receive a response in time.

Common causes: Slow application, database delay, network issues, or a timeout setting that is too short.

How to fix: Check application logs, database performance, network connectivity, and proxy timeout settings.

### 404 — Not Found

Meaning: The requested URL or resource cannot be found.

Common causes: Wrong URL, missing application route, or incorrect Ingress path rules.

How to fix: Verify the URL, Ingress rules, Service mapping, and application routes.

Interview tip: First check whether the error comes from the application, Ingress controller, or load balancer. The same HTTP error can have different causes depending on where it originates.
