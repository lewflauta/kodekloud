# Day 7: Linux SSH Authentication

### OBJECTIVES

Set up password-less SSH authentication from the `thor` user on the jump host to all application servers (Stratos Datacenter) via their respective sudo users (e.g., `tony` on app server 1). This will allow automated scripts on the jump host to perform operations across all app servers without hanging on interactive password prompts.

### PREREQS

- Access to the jump host terminal.
    
- Logged in or switched to the `thor` user.
    
- IP addresses or hostnames of the target app servers (e.g., `stapp01`, `stapp02`, `stapp03`).
    
- Sudo usernames for each target server (e.g., `tony`, `steve`, `banner`).
    
- Initial passwords for the target users to authorize the initial key transfer.
    

### TECH

- Linux
    
- SSH (`ssh`, `ssh-keygen`, `ssh-copy-id`)
    

### STEPS TAKEN

1. **Generate the SSH Key Pair:** On the jump host, acting as the `thor` user, generate a new RSA SSH key pair. It is critical to leave the passphrase empty when prompted; otherwise, the automated scripts will still pause to ask for the passphrase.
    
    Bash
    
    ```
    ssh-keygen -t rsa
    ```
    
2. **Distribute the Public Key:** Use the `ssh-copy-id` utility to securely append `thor`'s newly generated public key to the `~/.ssh/authorized_keys` file on each target app server. You will be prompted for the target user's password one last time.
    
    Bash
    
    ```
    ssh-copy-id tony@stapp01
    ssh-copy-id steve@stapp02
    ssh-copy-id banner@stapp03
    ```
    

### VERIFICATION STEPS

To verify the setup was successful, attempt to SSH into each application server from the `thor` user. The connection should establish immediately without prompting for a password.

Bash

```
ssh tony@stapp01
exit
ssh steve@stapp02
exit
ssh banner@stapp03
exit
```

### KEY TAKEAWAYS

- **SSH Keys:** Asymmetric cryptography (public/private key pairs) provides a highly secure and automatable method for server-to-server authentication.
    
- **Automation Enabler:** Password-less SSH is a foundational concept in DevOps, heavily relied upon by tools like Ansible, Jenkins, and custom cron scripts to execute remote commands seamlessly.
    
- **ssh-copy-id:** This command is the safest and most efficient way to transfer public keys. It automatically creates the `.ssh` directory and `authorized_keys` file if they don't exist, and ensures the correct file permissions are set.
    

### USEFUL COMMAND FLAGS

- `ssh-keygen -t rsa`: Specifies the type of key to create (`rsa`, `ed25519`, etc.).
    
- `ssh-keygen -b 4096`: Specifies the number of bits in the key (higher is more secure; 2048 is default for RSA, 4096 is recommended).
    
- `ssh-copy-id -i ~/.ssh/id_rsa.pub`: Explicitly defines which identity file (public key) to copy, useful if you have multiple key pairs on your machine.
    

### WHAT TO WATCH OUT FOR

- **Passphrases:** Do not accidentally enter a passphrase when running `ssh-keygen`. If you do, your keys are secure, but you will defeat the purpose of "password-less" automation.
    
- **File Permissions:** If setting this up manually without `ssh-copy-id`, strict permissions are required by the SSH daemon: the remote `.ssh` directory must be `700` (`rwx------`) and the `authorized_keys` file must be `600` (`rw-------`). If permissions are too open, SSH will silently ignore the keys and fall back to password authentication.
    

### SUMMARY CODEBLOCK OF SOLUTION

Bash

```
# Ensure you are operating as the thor user
su - thor

# Generate SSH Key Pair (Press Enter for all prompts to skip passphrase)
ssh-keygen -t rsa -b 4096

# Copy the public key to App Server 1 (Enter tony's password when prompted)
ssh-copy-id tony@stapp01

# Copy the public key to App Server 2 (Enter steve's password when prompted)
ssh-copy-id steve@stapp02

# Copy the public key to App Server 3 (Enter banner's password when prompted)
ssh-copy-id banner@stapp03

# Verification
ssh tony@stapp01 "echo 'Successfully logged into App Server 1'"
ssh steve@stapp02 "echo 'Successfully logged into App Server 2'"
ssh banner@stapp03 "echo 'Successfully logged into App Server 3'"
```