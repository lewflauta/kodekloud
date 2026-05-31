```
ssh <username>@<app-server-ip>
sudo yum install -y cronie
sudo systemctl start crond
sudo systemctl enable crond
sudo crontab -e
*/5 * * * * echo hello > /tmp/cron_text


```

---

# Day 6: Scheduled Tasks with Cron (Nautilus Automation)

### Objective

Deploy and test a sample scheduled task via cron across all Nautilus App Servers in the Stratos Datacenter. This requires installing the necessary package, enabling the daemon, and scheduling a recurring job for the `root` user to ensure the automation framework functions correctly before production script deployment.

### Prerequisites

* SSH credentials for all target App Servers (App Server 1, App Server 2, and App Server 3).
* `sudo` privileges on all servers to perform package installations and modify root-level cron configurations.

### Tech Used

* **OS:** Linux (CentOS/RHEL-based)
* **CLI Tools:** Bash, SSH, `yum` / `dnf`, `crontab`
* **Services:** `crond` (Cron Daemon)
* **Concepts:** Task Scheduling, Automation, Crontab Syntax

### Steps Taken

Perform the following steps on **all App Servers** (App Server 1, App Server 2, and App Server 3):

1. **Connect to the Target Server:** SSH into the server using your assigned credentials.
```bash
ssh <username>@<app-server-ip>

```


2. **Install the Cronie Package:**
Install the utility that provides the standard fallback cron daemon.
```bash
sudo yum install -y cronie

```


3. **Start and Enable the Cron Service:**
Start the service immediately and enable it to persist across future system reboots.
```bash
sudo systemctl start crond
sudo systemctl enable crond

```


4. **Configure the Cron Job for the Root User:**
Open the root user's crontab for editing.
```bash
sudo crontab -e

```


Add the following line to schedule the job to run every 5 minutes:
```text
*/5 * * * * echo hello > /tmp/cron_text

```


*(Alternatively, to safely inject the job non-interactively without opening the editor: `sudo crontab -l 2>/dev/null | { cat; echo "*/5 * * * * echo hello > /tmp/cron_text"; } | sudo crontab -`)*

### Steps for Verifications of Task

1. **Verify Cron Service Status:**
Ensure the `crond` background daemon is actively running.
```bash
sudo systemctl status crond

```


2. **List Active Root Cron Jobs:**
Confirm that the job was accurately injected into the root user's configuration.
```bash
sudo crontab -l

```


3. **Check Automation Execution:**
Wait up to 5 minutes, then check if the file was created and contains the expected string.
```bash
cat /tmp/cron_text

```


*Expected output: `hello*`

### Key Takeaways

* **Automation Infrastructure:** System automation frequently relies on time-based schedulers like cron. Ensuring the packages are uniform and services are enabled across all infrastructure fleets is a key baseline DevOps task.
* **Service Persistence:** Simply starting a service with `systemctl start` is temporary. Using `systemctl enable` ensures that your automation architecture survives a server crash or a maintenance cycle reboot.

### Useful Command Flags

* `crontab -e`: Opens the current user's cron schedule configuration file for editing.
* `crontab -l`: Lists the scheduled cron jobs for the current user.
* `systemctl enable <service>`: Configures the system's initialization manager to automatically launch the specified service at boot time.

### What to Watch For

* **All Servers Rule:** Ensure you don't miss any targets. This must be successfully configured across **all three** app servers.
* **Cron Syntax Accuracy:** Double-check your asterisks and slashes (`*/5 * * * *`). An extra space or a mistyped character will lead to a syntax failure, preventing the cron daemon from executing the job.
* **Target User Context:** The task specifies configuring this for the **root** user. Ensure you are either running `sudo crontab -e` or editing the crontab while fully escalated to the root account. If you accidentally run `crontab -e` as your standard non-root user account, validation will fail.