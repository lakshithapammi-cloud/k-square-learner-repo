# Day 3 – Terraform and Infrastructure as Code

## 1. What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool used to create, manage and delete cloud infrastructure using configuration files instead of manually creating resources.

## 2. Types of Infrastructure as Code Tools

| Type | Purpose | Example |
|---|---|---|
| Infrastructure Provisioning | Creates cloud resources | Terraform |
| Configuration Management | Configures existing servers | Ansible |
| Server Templating | Creates reusable machine images | Packer |

## 3. Terraform Commands

| Command | Purpose |
|---|---|
| terraform init | Initializes Terraform and downloads providers |
| terraform validate | Validates configuration files |
| terraform plan | Previews infrastructure changes |
| terraform apply | Implements infrastructure changes |
| terraform destroy | Deletes managed resources |
| terraform state list | Lists resources managed by Terraform |
| terraform output | Displays configured output values |

## 4. Terraform Configuration Files

| File | Purpose |
|---|---|
| main.tf | Defines infrastructure resources |
| variables.tf | Defines input variables |
| outputs.tf | Displays resource information |
| storage.tf | Defines the S3 bucket |
| terraform.tfvars | Stores variable values |
| terraform.tfstate | Tracks infrastructure resources |
| start-app.sh | Installs and starts ClaimDesk |
| .terraform.lock.hcl | Records provider versions and checksums |

## 5. ClaimDesk Deployment

I used Terraform to provision the infrastructure required to run ClaimDesk on AWS.

The infrastructure included:

- EC2 instance to run the application.
- Security group to control network access.
- Ubuntu AMI as the operating system.
- Startup script to install Docker and run ClaimDesk.

The application was configured to allow HTTP access from an authorized IP address.

## 6. Job A – S3 Bucket Creation

I added a storage.tf file to create an S3 bucket for storing claim documents.

S3 allows documents to be stored separately from the application server.

Commands used:

```bash
terraform plan
terraform apply
terraform state list
terraform output
aws s3 ls
```

The main learning was how to extend existing infrastructure by adding a new resource without unnecessarily replacing other resources.

## 7. Job B – Infrastructure Drift

Infrastructure drift happens when someone manually changes a cloud resource outside Terraform.

I worked with a security group rule that temporarily allowed public HTTP access in the lab environment.

Terraform can detect this difference between the actual infrastructure and the configuration files.

Commands used:

```bash
terraform plan
terraform apply
terraform plan
```

The main learning was that Terraform helps maintain infrastructure according to its defined configuration.

## 8. Job C – Destroy and Rebuild

I performed the infrastructure handover exercise by destroying the existing resources and rebuilding them using a fresh copy of the Terraform configuration.

Commands used:

```bash
terraform destroy
terraform init
terraform plan
terraform apply
```

This exercise demonstrated that another person can recreate infrastructure using the same configuration files and appropriate input values.

However, rebuilding infrastructure does not automatically recover previous application data. Separate storage and database backups are required.

## 9. Job D – Dangerous Terraform Plan

I explored how changing the application environment from dev to demo affects the infrastructure.

Changing the environment modifies the startup script. Since the EC2 configuration enables replacement when user data changes, Terraform can propose replacing the instance.

I reviewed the plan instead of applying the potentially destructive change.

The main learning was that even a small configuration change can cause resource replacement and possible data loss.

## 10. Key Learnings

- Terraform automates infrastructure provisioning.
- Configuration files make infrastructure reproducible.
- Terraform state tracks existing resources.
- Security groups control application access.
- Infrastructure drift can be detected and corrected.
- Infrastructure recovery and data recovery are different.
- Terraform plans must be reviewed before applying changes.
- Sensitive configuration and state files should not be pushed to GitHub.
