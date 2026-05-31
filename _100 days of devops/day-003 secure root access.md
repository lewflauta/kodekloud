```
ssh <username>@<app-server-ip>
sudo vi /etc/ssh/sshd_config
PermitRootLogin no
sudo systemctl restart sshd
```
---

|Application Server 1|Dynamic|stapp01|tony|Ir0nM@n|Hosts Nautilus Application 1|
|Application Server 2|Dynamic|stapp02|steve|Am3ric@|Hosts Nautilus Application 2|
|Application Server 3|Dynamic|stapp03|banner|BigGr33n|Hosts Nautilus Application 3|# Day 3: Secure Root Access (xFusionCorp Industries)

### OBJECTIVE

Disable direct SSH root login across all App Servers in the Stratos Datacenter to comply with newly rolled-out security protocols by the xFusionCorp Industries security team.

### PREREQUISITES

* SSH credentials for all target App Servers (typically App Server 1, 2, and 3).
* User accounts with `sudo` privileges on each server to edit configuration files and restart system services.

### TECH

* **OS:** Linux
* **CLI Tools:** Bash, SSH, text editors (`vi`/`nano` or `sed`)
* **Services:** OpenSSH (`sshd`), `systemd`
* **Concepts:** Server Hardening, Security Compliance

### STEPS TAKEN

1. **Connect to the Target Server:** SSH into the first App Server using standard user credentials. Repeat these steps for all required App Servers.
```bash
ssh <username>@<app-server-ip>

```


2. **Edit the SSH Daemon Configuration:**
Open the `/etc/ssh/sshd_config` file using a text editor with `sudo` privileges.
```bash
sudo vi /etc/ssh/sshd_config

```


3. **Modify PermitRootLogin:**
Locate the line containing `PermitRootLogin`. It may be commented out or set to `yes`. Change it to `no`.
```text
PermitRootLogin no

```


> **Pro Tip:** Alternatively, you can use a one-liner `sed` command to achieve this without opening an interactive editor:
> `sudo sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config`


4. **Restart the SSH Service:**
Apply the changes by restarting the OpenSSH daemon.
```bash
sudo systemctl restart sshd

```



### VERIFICATION STEPS

1. **Attempt Root SSH Login:**
From your jump host or local machine, attempt to SSH directly into the modified server as the `root` user.
```bash
ssh root@<app-server-ip>

```


2. **Confirm Denial:**
The connection should be rejected (e.g., `Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password)`). This confirms the restriction is successfully in place.

### KEY TAKEAWAYS

* Disabling direct root login is a fundamental security practice. It forces administrators to log in using their personal, unprivileged accounts before escalating to `root` via `sudo` or `su`.
* This practice ensures a clear audit trail in system logs, attributing administrative actions to specific individuals rather than a shared, anonymous root account.

### USEFUL COMMAND FLAGS

* `systemctl restart <service>`: Stops and immediately starts a system service, forcing it to read newly updated configuration files.
* `systemctl status sshd`: Highly useful to verify if the SSH daemon restarted successfully without errors.
* in vim /searchForString {enter}n for next instance
	* $ to get to end of the line

### WHAT TO WATCH FOR

* **Restarting the Service:** Modifying the `sshd_config` file does nothing until the `sshd` service is actually restarted. Don't skip the final step.
* **Server Scope:** The task specifies **all** app servers. Make sure you don't just secure App Server 1; you must repeat the configuration and restart steps on App Server 2 and App Server 3 as well.
* **Syntax Errors:** Be careful when editing `sshd_config`. A syntax error in this file could potentially prevent *any* new SSH connections if the service fails to restart properly. Check the service status if you are unsure.
* I didn't properly save out of stapp01
* restart services to make sure.
