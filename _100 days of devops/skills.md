This 100-day progression represents a complete, hands-on bootcamp for **DevOps Engineering and Systems Administration**.

While the previous syllabi focused on MLOps and AWS Cloud Architecture, this curriculum zeroes in on the open-source and platform-agnostic tools required to automate, deploy, and manage distributed infrastructure. It covers exactly the kind of stack needed to maintain a bare-metal Kubernetes homelab or to contribute effectively to real-world DevOps environments like the KubeCraft program.

Here is a breakdown of the specific skills and toolsets contained in this course, grouped by functional area:

### 1. Linux Administration & Server Hardening (Days 1–20)

* **System Security:** Setting up non-interactive and expiring users, securing root SSH access, and managing script execution permissions.
* **Server Hardening:** Installing and configuring SELinux and configuring IPtables for network security.
* **Service Management:** Writing Bash scripts, configuring cron jobs, and troubleshooting processes.
* **Web & Database Servers:** Installing, configuring, and connecting Nginx (as a load balancer and with SSL), Tomcat, MariaDB, and PostgreSQL.

### 2. Version Control Mastery with Git (Days 21–34)

* **Repository Management:** Setting up Git on a storage server, cloning, forking, and managing remotes.
* **Collaboration Workflows:** Branching, merging, resolving merge conflicts, and managing pull requests.
* **Advanced Git Operations:** Executing hard resets, stashing changes, rebasing, cherry-picking commits, and utilizing Git hooks for automation.

### 3. Containerization with Docker (Days 35–47)

* **Image Management:** Writing Dockerfiles, pulling images, and creating new images directly from running containers.
* **Container Operations:** Deploying apps (like Nginx and Python), copying files, and mapping ports.
* **Orchestration & Networking:** Creating isolated Docker networks and defining multi-container environments using Docker Compose.

### 4. Kubernetes Orchestration (Days 48–67)

* **Cluster Deployments:** Deploying Pods and managing full applications (like Grafana, Redis, MySQL) using Kubernetes Deployments.
* **Lifecycle Management:** Executing rolling updates, rolling back to previous versions, and setting resource limits.
* **Storage & Configuration:** Managing Persistent Volumes, Shared Volumes, and resolving VolumeMount issues.
* **Advanced Architecture:** Utilizing Sidecar containers, Init containers, managing environment variables, and securely handling Kubernetes Secrets.

### 5. Continuous Integration & Delivery (CI/CD) with Jenkins (Days 68–81)

* **Jenkins Administration:** Setting up the server, installing plugins, managing user access, and configuring slave nodes for distributed builds.
* **Job Configuration:** Creating parameterized builds, scheduled jobs, and database backup routines.
* **Pipeline Development:** Building chained builds, conditional pipelines, deployment jobs, and comprehensive multistage CI/CD pipelines.

### 6. Configuration Management with Ansible (Days 82–93)

* **Infrastructure Automation:** Writing Ansible playbooks and managing inventory for application server testing.
* **Module Execution:** Utilizing core modules (`ping`, package installation, `blockinfile`, `lineinfile`) to manage files and services across multiple nodes.
* **Dynamic Configuration:** Managing Access Control Lists (ACLs), utilizing Jinja2 templates for dynamic file generation, and applying Ansible conditionals.

### 7. Infrastructure as Code with Terraform (Days 94–100)

* **AWS Resource Provisioning:** Writing declarative code to create VPCs, secure private subnets, Security Groups, and EC2 instances.
* **Security & Monitoring:** Provisioning IAM Policies (including DynamoDB access) and configuring CloudWatch alarms purely through Terraform state.

**In summary:** This course takes you from foundational Linux terminal commands and sysadmin troubleshooting all the way through to automating full-scale Kubernetes cluster deployments using modern CI/CD and Infrastructure as Code workflows.