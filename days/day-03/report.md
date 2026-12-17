# Day 3 – Field Report: ClaimDesk Infrastructure

## 1. Summary for Ramesh

I worked on provisioning and managing ClaimDesk infrastructure using Terraform on AWS. The configuration defines an EC2 instance, security group and S3 bucket. The infrastructure can be recreated using the same configuration files and appropriate input values. Application access is restricted through the security group. This exercise also demonstrated infrastructure drift, resource replacement and the importance of reviewing Terraform plans.

## 2. What I Did

### Job A – A Home for Claim Documents

I added an S3 bucket using the storage.tf configuration file.

**Why it matters to Meridian:**

Claim documents can be stored independently of the application server. This reduces dependency on a single EC2 instance and helps separate application infrastructure from document storage.

**Actual plan output:**

To be added from my terminal output.

### Job B – Somebody Left the Door Open

I worked on detecting a manual change to the security group using Terraform.

Terraform compares the actual AWS infrastructure with the configuration and identifies changes required to restore the intended state.

**Actual plan output:**

To be added from my terminal output.

**What I would ask before closing the door:**

I would check why the rule was added, who approved it and whether removing it would affect any existing business operations.

### Job C – The Handover Test

I performed the destroy and rebuild exercise using a fresh copy of the Terraform configuration.

The infrastructure configuration allows the EC2 instance, security group and S3 bucket to be recreated.

**Rebuild time:**

To be added from my terminal output.

**What came back and what did not:**

Infrastructure resources can be recreated from code. Previous application data cannot be automatically recovered without persistent storage or backups.

### Job D – Dangerous Terraform Plan

I explored the effect of changing the application environment from dev to demo.

This change can trigger EC2 instance replacement because it modifies the startup script.

The purpose of this exercise was to understand the importance of reviewing a Terraform plan before applying changes that could cause downtime or data loss.

## 3. One Risk I See

The application and database run on the same server. Replacing or destroying the server could result in data loss.

I would recommend maintaining regular database backups and using separate persistent storage for important application data.

## 4. How I Used AI

I used AI to understand Terraform configuration files, infrastructure provisioning, drift detection and resource replacement.

The most useful concept I learned was why changing a small configuration value can trigger the replacement of an entire EC2 instance.

I also learned how to review Terraform plans before applying infrastructure changes.

## 5. One Problem I Hit

While preparing my GitHub submission, I encountered an incorrect source directory and a Git merge issue caused by an existing Kubernetes modification.

I corrected the source directory, temporarily preserved the existing modification and synchronized my fork.

I then copied the Terraform configuration files into the Day 3 folder without including sensitive state or variable files.

## 6. Conclusion

This practical exercise helped me understand how Terraform manages infrastructure throughout its lifecycle, from creation and modification to destruction and rebuilding.
