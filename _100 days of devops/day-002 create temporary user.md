
|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Application Server 1|Dynamic|stapp01|tony|Ir0nM@n|Hosts Nautilus Application 1|
```
ssh tony@stapp01
sudo useradd -e 2027-02-17 james

[tony@stapp01 ~]$ sudo chage -l james
Last password change                                    : May 30, 2026
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : Feb 17, 2027
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
[tony@stapp01 ~]$ 
```
---

# Day 2: Temporary User Access Management (Nautilus Project)

### OBJECTIVE

Create a temporary user account named `james` on **App Server 1** in the Stratos Datacenter to grant limited-duration access for the Nautilus project. The account must be configured to automatically expire on `2027-02-17` and the username must be strictly in lowercase.

### PREREQS

* SSH credentials for App Server 1 (available in the KodeKloud "Details of all Users and Servers" section).
* `sudo` or `root` privileges on App Server 1 to execute user management commands.

### TECH

* **OS:** Linux
* **CLI Tools:** Bash, SSH
* **Concepts:** User Management, Security & Access Control

### STEPS TAKEN

1. **Connect to the Target Server:** SSH into App Server 1 using the provided credentials.
```bash
ssh <username>@<app-server-1-ip>

```


2. **Create the User with an Expiry Date:**
Use the `useradd` command with the `-e` flag to specify the exact date the account should expire.
```bash
sudo useradd -e 2027-02-17 james

```



### VERIFICATION STEPS

1. **Verify User Creation:**
Confirm that the user `james` was successfully created on the system.
```bash
id james

```


2. **Verify Account Expiry Date:**
Check the account aging information to ensure the expiration date was set correctly.
```bash
sudo chage -l james

```


*Look for the "Account expires" line in the output, which should read `Feb 17, 2027`.*

KEY TAKEAWAYS

* Automatically expiring user accounts is a crucial security practice when granting temporary access to contractors or developers, ensuring you don't leave orphaned, active accounts on your servers.
* The `useradd` command handles both the creation and configuration of a user in a single step when utilizing the correct flags.

### USEFUL COMMAND FLAGS

* `useradd -e <YYYY-MM-DD>`: Sets the date on which the user account will be disabled. The date must be specified in the `YYYY-MM-DD` format.
* `chage -l <username>`: Lists the password and account aging information for the specified user.

### WHAT TO WATCH FOR

* **Date Format:** Ensure the expiry date is typed exactly in the `YYYY-MM-DD` format. Any deviation will result in an invalid date error.
* **Case Sensitivity:** Linux usernames are case-sensitive. Ensure `james` is typed entirely in lowercase as required by the standard protocol.
* **Permissions:** You must have elevated privileges to run `useradd` and view details via `chage`. Don't forget to prepend commands with `sudo`.