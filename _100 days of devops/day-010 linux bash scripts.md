# Day 010: Linux Bash Scripts - Archive Media

## OBJECTIVE
1. Automate the archiving of website content files from a static website running on App Server 1.
2. Store a temporary local copy of the archive on App Server 1.
3. Securely transfer the archive to the Nautilus Storage Server for persistent validation.
4. Ensure the script runs non-interactively (without password prompts) and without using `sudo` internally.

## PREREQS
1. Access to App Server 1 (e.g., via user `tony`).
2. Network connectivity from App Server 1 to the Nautilus Storage Server.
3. SSH keys configured between App Server 1 and the Storage Server to allow passwordless file transfers.

## TECH
1. Linux Bash Scripting
2. Secure Copy Protocol (`scp`)
3. `zip` utility

## STEPS TAKEN
1. Installed the `zip` package manually on App Server 1 since it is a prerequisite for creating the archive.
2. Generated an SSH keypair for the user (`tony`) on App Server 1 and copied the public key to the Nautilus Storage Server to ensure passwordless `scp` transfers.
3. Created the `/scripts` directory on App Server 1 to house the automation scripts.
4. Authored the `media_archive.sh` script to compress the target directory (`/var/www/html/media`), save it to the local `/archives/` directory, and push it to the Storage Server.
5. Granted executable permissions to the script so the designated user can run it.

## VERIFICATION STEPS
1. Execute the script manually as the designated user: `bash /scripts/media_archive.sh`.
2. Verify the zip file exists locally: `ls -l /archives/xfusioncorp_media.zip`.
3. SSH into the Nautilus Storage Server and verify the archive arrived successfully: `ls -l /archives/xfusioncorp_media.zip`.

## KEY TAKEAWAYS
1. **Separation of Privileges:** Writing scripts that do not rely on `sudo` enforces better security practices and principle of least privilege.
2. **Passwordless Automation:** Utilizing SSH keys for `scp` is the industry standard for secure, non-interactive script automation between servers.

## USEFUL COMMAND FLAGS
1. `zip -r`: Zips directories recursively, capturing all files and subdirectories.
2. `ssh-keygen -t rsa`: Generates an RSA SSH keypair for authentication.
3. `ssh-copy-id`: Easily installs an SSH public key on a remote machine's `authorized_keys` as a specific user.
4. `chmod +x`: Changes file permissions to make a script executable.

## WHAT TO WATCH OUT FOR
1. **Missing Directories:** The `/archives/` and `/scripts/` directories might not exist by default and must be created before the script runs.
2. **SSH Fingerprint Prompts:** The very first time you connect to a new server via `scp`, it may prompt you to accept the host key (StrictHostKeyChecking). Do a manual SSH or SCP run once beforehand to add the host to `known_hosts`, or pass `-o StrictHostKeyChecking=no` in your script.
3. **Storage Server Credentials:** Ensure you replace the placeholder `storage_user` and `storage_server_ip` in the script with the actual KodeKloud environment details (e.g., `natasha@ststor01`).

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# 1. Install required zip package (Run as a user with sudo privileges beforehand)
sudo yum install zip -y   # Use apt-get if on a Debian/Ubuntu based server


# 2. Setup Passwordless SSH (Run as the user who will execute the script, e.g., tony)
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa
ssh-copy-id storage_user@storage_server_ip  # Replace with actual user and host, e.g., natasha@ststor01

# 3. Create necessary directories
sudo mkdir -p /scripts
sudo mkdir -p /archives
sudo chown tony:tony /scripts /archives   # Ensure the user has write access

# 4. Create the bash script
sudo vi /scripts/media_archive.sh
cat << 'EOF' > /scripts/media_archive.sh
#!/bin/bash

# Define variables
SOURCE_DIR="/var/www/html/media"
LOCAL_ARCHIVE="/archives/xfusioncorp_media.zip"
REMOTE_USER="natasha"       # Change to target user (e.g., natasha)
REMOTE_HOST="ststor01"  # Change to target host (e.g., ststor01)
REMOTE_DIR="/archives/"

# Step A & B: Create zip archive and save locally
zip -r $LOCAL_ARCHIVE $SOURCE_DIR

# Step C & D: Copy archive to Nautilus Storage Server without asking for password
scp -o StrictHostKeyChecking=no -q $LOCAL_ARCHIVE $REMOTE_USER@$REMOTE_HOST:$REMOTE_DIR

EOF
# Change file ownership to tony so he can modify/execute it sudo chown tony:tony /scripts/media_archive.sh

# 5. Make the script executable
sudo chmod +x /scripts/media_archive.sh

# 6. Execute the script to test
/scripts/media_archive.sh