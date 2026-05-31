Here is the formatted Markdown file ready for your GitHub repository.

---

# KodeKloud 100 Days of DevOps - Day 8: Install Ansible

## OBJECTIVES

Install Ansible version 4.8.0 on the Jump host using `pip3` only. Ensure the Ansible binary is available globally so that all users on the system can execute Ansible commands.

## PREREQS

* SSH access to the Jump host.
* `sudo` or `root` privileges to perform a system-wide installation.
* `python3` and `pip3` installed on the Jump host.

## TECH

* Linux
* Python 3 / `pip3`
* Ansible

## STEPS TAKEN

1. **Connect to the Jump Host**: Log in to the target jump host server where the Ansible controller will be configured.
2. **Install Ansible globally**: Execute the installation using `sudo` and `pip3`, specifying the exact version (4.8.0). Running this with `sudo` ensures the binaries are placed in a global executable directory (e.g., `/usr/local/bin` or `/usr/bin`), making it accessible to all users.

## VERIFICATION STEPS

1. Run the Ansible version command to ensure it is installed correctly.
2. Verify that it outputs version `4.8.0`.
3. (Optional) Switch to a secondary standard user and run `ansible --version` to confirm global path accessibility.

## KEY TAKEAWAYS

* Package managers like `pip3` allow for strict version pinning using the `==` operator, which is crucial in configuration management to avoid unexpected behavior from version drift.
* Running `pip3 install` as a standard user without `sudo` (or using the `--user` flag) places the binary in the user's `~/.local/bin` directory. To make a Python package available to *all* users, it must be installed with elevated privileges.

## USEFUL COMMAND FLAGS

* `==<version_number>` (pip3): Forces the installation of a specific version of a package.
* `--version` (ansible): Displays the installed version, the active configuration file, the module search path, and the Python version it depends on.

## WHAT TO WATCH OUT FOR

* **Do not use the `--user` flag** with `pip3` for this task. It restricts the installation to the current user, which will cause the task to fail the "globally available" requirement.
* System package managers (like `apt` or `yum`) might conflict with `pip3` installations. Sticking strictly to `pip3` as requested avoids overlapping binary paths.

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# Install Ansible version 4.8.0 globally
sudo pip3 install ansible==4.8.0

# Verify the version and global installation
ansible --version

```