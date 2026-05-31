

---

# Day 1: Creating a User with a Non-Interactive Shell

### Objective

Create or modify specific user accounts (`kareem` on App Server 2, and `ammar` on App Server 1) so they are assigned a non-interactive shell (`/sbin/nologin`). This enforces the principle of least privilege, ensuring these accounts can be used for background services or automated tools without being allowed to log into the server like a normal human user.

### Prerequisites

* SSH credentials for the target application servers:
* **App Server 1 (stapp01):** User `tony`
* **App Server 2 (stapp02):** User `steve`


* `sudo` privileges on the target servers to execute user management commands.

### Tech Used

* **OS:** Linux
* **CLI Tools:** Bash, SSH
* **Concepts:** User Management, System Security, Principle of Least Privilege

### Steps Taken

1. **Configure App Server 2:** Connect via SSH using the provided credentials.
```bash
ssh steve@stapp02

```


Create the new user `kareem` and explicitly set their shell to `/sbin/nologin`.
```bash
sudo useradd -s /sbin/nologin kareem

```


2. **Configure App Server 1:**
Connect via SSH to the first application server.
```bash
ssh tony@stapp01

```


Depending on whether the user `ammar` already exists or needs to be created, use the appropriate command to set the non-interactive shell:
```bash
# If creating a new user:
sudo useradd -s /sbin/nologin ammar

# If modifying an existing user:
sudo usermod -s /sbin/nologin ammar

```



### Steps for Verifications of Task

1. **Check the Passwd File:**
Confirm that the user was created successfully and that the correct shell is assigned by checking the `/etc/passwd` file.
```bash
grep kareem /etc/passwd

```


2. **Review the Output:**
The output should look similar to the following, confirming the shell at the very end of the line:
`kareem:x:1001:1001::/home/kareem:/sbin/nologin`

### Key Takeaways

* Assigning a non-interactive shell (`/sbin/nologin` or `/bin/false`) is a core security practice.
* Service accounts and background tasks should only have the exact permissions they need to run. If an attacker manages to compromise a background service, having the account tied to `/sbin/nologin` prevents them from easily opening an interactive terminal to explore or manipulate your server.

### Useful Command Flags

* `useradd -s <shell>`: The `-s` flag defines the login shell for the new user account.
* `usermod -s <shell>`: The `-s` flag changes the login shell for an already existing user account.
* `sudo -i`: Switches the current session to the root user, loading root's environment variables (useful if you have many administrative commands to run).

### What to Watch For

* **Targeting the Correct Server:** Ensure you are logging into the correct server for each specific user (e.g., `kareem` goes on `stapp02`, `ammar` goes on `stapp01`).
* **Correct Shell Path:** The path to the nologin shell must be absolute and exact (`/sbin/nologin`). A typo here could break the account or leave it insecure.
* **Administrative Rights:** Standard users cannot create or modify other users. Always remember to prefix user management commands with `sudo` or switch to the root user beforehand.