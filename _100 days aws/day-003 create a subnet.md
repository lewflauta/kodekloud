The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition.

For this task, create one subnet named devops-subnet under default VPC.


Use below given AWS Credentials: (You can run the showcreds command on aws-client host to retrieve these credentials)
Console URL 	https://703570702606.signin.aws.amazon.com/console?region=us-east-1
Username 	kk_labs_user_858758
Password 	kyYnmk%Lka9x
Start Time 	Tue May 26 18:28:40 UTC 2026
End Time 	Tue May 26 19:28:40 UTC 2026


Notes:

    Create the resources only in us-east-1 region.

    To display or hide the terminal of the AWS client machine, you can use the expand toggle button as shown below:

---

For Day 3 of KodeKloud's **100 Days of Cloud (AWS)** challenge, your task is to **Create a Subnet**.

A Virtual Private Cloud (VPC) is like your own private network in the cloud, and a **Subnet** is a smaller chunk of that network isolated for specific resources (like public web servers or private databases).

Here are the typical requirements for this lab:

- **Subnet Name:** `devops-subnet` _(Note: check your specific lab instructions, occasionally the task asks for `datacenter-subnet` instead)._
    
- **VPC:** Default VPC
    
- **Region:** `us-east-1` (N. Virginia)
    
- **Availability Zone:** Any (e.g., `us-east-1a`)
    
- **CIDR Block:** Any valid unused range within the default VPC (e.g., `172.31.10.0/24`)
    

You can complete this task using the AWS Management Console or the AWS CLI.

### Option A: Using the AWS Console (UI)

1. **Log in & Check Region:** Log into the AWS Console. Look at the top-right corner to ensure your region is set to **US East (N. Virginia) us-east-1**.
    
2. **Navigate to VPC:** Search for "VPC" in the top search bar and open the VPC dashboard.
    
3. **Go to Subnets:** In the left-hand menu, click on **Subnets**, then click the orange **Create subnet** button.
    
4. **Select your VPC:** * Under the _VPC ID_ dropdown, select the **Default VPC** (it will be the only one there and look like `vpc-xxxxxxx`).
    
5. **Configure Subnet Settings:**
    
    - **Subnet name:** `devops-subnet` (or the name specified in your task)
        
    - **Availability Zone:** Select `us-east-1a`
        
    - **IPv4 CIDR block:** The default VPC generally has a CIDR of `172.31.0.0/16`. To carve out a valid slice of that, enter `172.31.10.0/24`. _(This gives you 256 IP addresses)._
        
6. **Save:** Scroll to the bottom and click **Create subnet**.
    

### Option B: Using the AWS CLI

For DevOps engineers, creating networking infrastructure via the command line is highly recommended. Open the terminal in your KodeKloud lab and run these steps:

**Step 1: Identify your Default VPC ID**

You need to know the ID of the default VPC to attach the subnet to it. Run this command to save your default VPC ID into a variable:

Bash

```
VPC_ID=$(aws ec2 describe-vpcs \
    --filters "Name=isDefault,Values=true" \
    --region us-east-1 \
    --query 'Vpcs[0].VpcId' \
    --output text)
```

**Step 2: Create the Subnet**

Now, use the `$VPC_ID` variable to create the subnet. Replace `devops-subnet` in the tag specifications if your task requires a different name:

Bash

```
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 172.31.10.0/24 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=devops-subnet}]' \
    --region us-east-1
```

Once the command successfully outputs the JSON details of your newly minted subnet, you can hit the **Check** button in KodeKloud to complete Day 3!

---
That is a very common point of confusion in cloud labs! When the instructions don't explicitly give you a CIDR block, it generally means **the lab's grading script doesn't care what IP range you use**, as long as the subnet is successfully created with the correct tag (`devops-subnet`) in the correct VPC.

However, AWS still requires _you_ to pick one. To do that without getting an error, you have to play a quick game of "find the empty space."

Since you already saved your VPC ID to the `$VPC_ID` variable in your terminal, you can find an available subnet block in two quick steps:

### 1. Check the total space available in the VPC

First, find out the overarching IP range of the default VPC. Run this:

Bash

```
aws ec2 describe-vpcs \
  --vpc-ids $VPC_ID \
  --query 'Vpcs[0].CidrBlock' \
  --output text
```

_(For a default AWS VPC, this will almost always output `172.31.0.0/16`)_

### 2. Check what space is already taken

Next, see what chunks of that VPC are already being used by existing subnets:

Bash

```
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Subnets[*].CidrBlock' \
  --output text
```

_(This will likely output a list of blocks like `172.31.0.0/20`, `172.31.16.0/20`, `172.31.32.0/20`, etc., depending on how many Availability Zones are in `us-east-1`)_

### 3. Pick a block that isn't on that list

Your goal is to pick a CIDR block that fits _inside_ the VPC (`172.31.0.0/16`) but doesn't overlap with any of the taken blocks you just listed.

To keep it simple and avoid overlapping, administrators often just pick a small `/24` block from the very top end of the `/16` range. This is why I suggested `172.31.250.0/24` in the previous step—it is extremely unlikely to conflict with the default subnets AWS creates at the bottom of the range.

If `172.31.250.0/24` isn't on your "already taken" list, you are safe to plug it into your `create-subnet` command!

---

Perfect! You pulled the exact information we needed.

Looking at your terminal, you can see all the default subnets AWS provisioned for the different availability zones. The highest block they are using is `172.31.80.0/20` (which tops out at `172.31.95.255`).

Because your overall VPC spans all the way up to `172.31.255.255`, the entire upper end of the network is completely wide open. Since `172.31.250.0/24` is nowhere on your "taken" list, you are completely safe to use it without hitting an overlap error.

You can now run your creation command with that CIDR block added in:

Bash

```
aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 172.31.250.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=devops-subnet}]' \
  --region us-east-1
```

Once you hit enter and see the JSON output confirming the creation, you should be able to click the **Check** button on the lab task!
```
aws ec2 create-subnet     --vpc-id $VPC_ID     --cidr-block 172.31.250.0/24     --availability-zone us-east-1a     --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=devops-subnet}]'     --region us-east-1

```

