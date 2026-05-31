```

sudo yum install -y policycoreutils selinux-policy-targeted
sudo sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
rpm -qa | grep -i selinux
cat /etc/selinux/config | grep "^SELINUX="
```

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Application Server 1|Dynamic|stapp01|tony|Ir0nM@n|Hosts Nautilus Application 1|

---
# Day 5: SELinux Installation and Configuration (xFusionCorp Industries)

### Objective

Enhance the baseline security posture of **App Server 1** in the Stratos Datacenter by installing the necessary SELinux packages. Following the installation, permanently disable SELinux via the configuration file so that it remains disabled after tonight's scheduled maintenance reboot.

### Prerequisites

* SSH credentials for App Server 1 (found in the "Details of all Users and Servers" section).
* `sudo` or `root` privileges to install packages and modify system configuration files.

### Tech Used

* **OS:** Linux (CentOS/RHEL-based)
* **CLI Tools:** Bash, SSH, `yum` / `dnf`, text editors (`vi` or `sed`)
* **Concepts:** Package Management, Mandatory Access Control (SELinux), System Configuration

### Steps Taken

1. **Connect to the Target Server:** SSH into App Server 1 using the provided user credentials.
```bash
ssh <username>@<app-server-1-ip>

```


2. **Install SELinux Packages:**
Use the default package manager (`yum` or `dnf`) to install the core SELinux policies and utilities.
```bash
sudo yum install -y policycoreutils selinux-policy-targeted

```


3. **Permanently Disable SELinux:**
Modify the SELinux configuration file to set the default state to disabled upon the next boot. You can use a text editor like `vi` or a quick `sed` one-liner.
```bash
sudo sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config

```


*(Note: The task specifies not to reboot the server, as a scheduled maintenance reboot will apply these changes tonight.)*

### Steps for Verifications of Task

1. **Verify Package Installation:**
Check that the required SELinux packages were successfully installed on the system.
```bash
rpm -qa | grep -i selinux

```


2. **Verify Configuration Change:**
Output the contents of the SELinux configuration file to ensure the `SELINUX` directive is set exactly to `disabled`.
```bash
cat /etc/selinux/config | grep "^SELINUX="

```


*The output should explicitly read: `SELINUX=disabled*`

### Key Takeaways

* **Temporary vs. Permanent States:** Changing the SELinux state using CLI commands like `setenforce` only changes the runtime state (which resets on reboot). Editing `/etc/selinux/config` is required for permanent state changes.
* **Pre-Configuration Prep:** It is standard practice to install necessary security packages and stage them in a disabled or permissive state until all application configurations are tested, preventing unexpected downtime.

### Useful Command Flags

* `yum install -y`: The `-y` flag automatically answers "yes" to all prompts during the package installation, streamlining the process.
* `sed -i`: The `-i` flag edits the file "in-place," meaning it directly modifies the original file rather than just outputting the changes to the terminal.

### What to Watch For

* **Do Not Reboot:** The instructions explicitly state a reboot is already planned. Do not run `reboot` or `init 6`, as this might disrupt the validation checks or violate the strict task parameters.
* **Correct File Path:** Ensure you edit `/etc/selinux/config` (or the symlink `/etc/sysconfig/selinux`). Modifying the wrong file will result in the server booting with the wrong SELinux state.
* **Ignore Current Runtime Status:** As requested, do not worry about the output of the `sestatus` command right now. The validation engine will check your `/etc/selinux/config` file to ensure it is staged properly for the next boot.