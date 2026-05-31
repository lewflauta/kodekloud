# 100 Days of AWS - Day 5: Create gp3 Volume

The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the AWS cloud. To ensure a smooth transition and minimize disruption, the team is executing the migration in gradual phases by breaking down large tasks into smaller, more manageable units.

## OBJECTIVES

Create an Elastic Block Store (EBS) volume meeting the following requirements:

* **Name:** `devops-volume`
* **Volume type:** `gp3`
* **Volume size:** `2 GiB`

## PREREQS

* AWS Account Access
* AWS CLI installed and configured
* Credentials provided for `kk_labs_user_954911` operating in the `us-east-1` region.

## TECH

* AWS EC2 (Elastic Compute Cloud)
* AWS EBS (Elastic Block Store)
* AWS CLI

## STEPS TAKEN

**1. Create the EBS Volume**
Use the AWS CLI to create the volume. Since volumes are tied to a specific Availability Zone (AZ), we will deploy it to `us-east-1a` (a standard default AZ within the `us-east-1` region specified in your console URL). We also apply the required Name tag directly during creation.

```bash
aws ec2 create-volume \
    --volume-type gp3 \
    --size 2 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=devops-volume}]'

```

## VERIFICATION STEPS

**1. Verify the Volume Status and Configuration**
To ensure the volume was created with the correct size, type, and name, query the AWS CLI for volumes matching our tag:

```bash
aws ec2 describe-volumes \
    --filters Name=tag:Name,Values=devops-volume \
    --query 'Volumes[*].[VolumeId, VolumeType, Size, State]' \
    --output table

```

## KEY TAKEAWAYS

* **Granular Migration:** Segmenting massive migrations into smaller tasks—like provisioning individual foundational resources—ensures better control, resource optimization, and risk mitigation.
* **gp3 Advantages:** The `gp3` volume type provides a baseline performance of 3,000 IOPS and 125 MiB/s throughput regardless of the volume size. This makes it highly cost-effective and predictable for general-purpose workloads compared to older generation volumes like `gp2`.

## USEFUL COMMAND FLAGS

* `--volume-type`: Specifies the underlying storage type of the volume (e.g., `gp2`, `gp3`, `io1`).
* `--size`: Defines the capacity of the volume in GiB.
* `--availability-zone`: Dictates which AZ the volume will reside in. *Note: EBS volumes can only be attached to instances in the same AZ.*
* `--tag-specifications`: Allows you to attach metadata (like a Name tag) to the resource the exact moment it is created, enforcing good tagging hygiene.
* `--query`: A powerful flag that filters the JSON output to display only the specific fields you care about.

## WHAT TO WATCH OUT FOR

* **Availability Zone Locking:** An EBS volume can only be attached to EC2 instances residing in the *exact same* Availability Zone. Always ensure your volume is created in the same AZ as its intended target compute instance.
* **Region Alignment:** Ensure your AWS CLI is configured to the correct region (`us-east-1` based on the provided URL) before running the creation command. If your default profile is set differently, you will need to append `--region us-east-1` to the commands.

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# Step 1: Create the gp3 volume with the specified size and name tag
aws ec2 create-volume \
    --volume-type gp3 \
    --size 2 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=devops-volume}]'

# Step 2: Verify the volume details to ensure compliance with requirements
aws ec2 describe-volumes \
    --filters Name=tag:Name,Values=devops-volume \
    --query 'Volumes[*].[VolumeId, VolumeType, Size, State]' \
    --output table

```