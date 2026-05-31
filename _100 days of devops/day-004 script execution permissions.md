```
sudo chmod a+rx /tmp/xfusioncorp.sh
-r-xr-xr-x  1 root root   40 May 30 03:16 xfusioncorp.sh

```

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Application Server 3|Dynamic|stapp03|banner|BigGr33n|Hosts Nautilus Application 3|

---


# Day 4: Script Execution Permissions (xFusionCorp Industries)

### OBJECTIVE

Grant executable permissions to the `/tmp/xfusioncorp.sh` backup script on **App Server 3** within the Stratos Datacenter. The permissions must be configured so that **all users** on the system have the capability to execute the script.

### PREREQS

* SSH credentials for App Server 3 (available in the "Details of all Users and Servers" section).
* `sudo` privileges on App Server 3 (in case the script is owned by `root` or another administrative user).

### TECH

* **OS:** Linux
* **CLI Tools:** Bash, SSH
* **Concepts:** Linux File Permissions, File Ownership, Automation

### STEPS TAKEN

1. **Connect to the Target Server:** SSH into App Server 3 using the provided credentials.
```bash
ssh <username>@<app-server-3-ip>

```


2. **Grant Executable Permissions:**
Use the `chmod` command to modify the file permissions. The `a+x` argument explicitly adds (`+`) the execute (`x`) permission for all (`a`) users (owner, group, and others).
```bash
sudo chmod a+rx /tmp/xfusioncorp.sh

```



VERIFICATION STEPS

1. **Check File Permissions:**
List the file details to verify the permissions have been updated correctly.
```bash
ls -l /tmp/xfusioncorp.sh

```


*Look at the output string on the far left (e.g., `-rwxr-xr-x`). You should see the `x` present in the owner, group, and others sections.*
2. **Test Execution (Optional but Recommended):**
Attempt to run the script simply to ensure the system recognizes it as an executable.
```bash
/tmp/xfusioncorp.sh

```



### KEY TAKEAWAYS

* Linux file permissions are broken down into three categories: Owner, Group, and Others (all users).
* Understanding how to assign execution rights (`x`) is critical for automating tasks like backups, as a script cannot run—even mechanically via cron jobs—without this permission set.
* Using symbolic mode (`a+x`) is a safe way to add a specific permission without accidentally altering the existing read (`r`) and write (`w`) permissions.

### USEFUL COMMAND FLAGS

* `chmod a+x <file>`: Adds the execute permission for **a**ll users.
* `chmod ugo+x <file>`: Functionally identical to `a+x` (adds execute for **u**ser, **g**roup, and **o**thers).
* `ls -l`: Outputs the "long" listing format, displaying file types, permissions, hard links, owner, group, size, and last modified date.

### WHAT TO WATCH OUT FOR

* **Target the Correct Server:** Ensure you are explicitly logged into **App Server 3**. Changing the file on the wrong server will result in task failure.
* **Path Accuracy:** Ensure you are targeting the exact file path requested (`/tmp/xfusioncorp.sh`).
* **Sudo Requirements:** If the script was placed there by `root`, a standard user will be denied permission to change its mode. Always use `sudo` if you encounter a "Operation not permitted" error.
* needs file a+rx