# Day 014: Linux Service Troubleshooting - Apache Port Configuration

## OBJECTIVE
1. Identify the faulty application server where the Apache service is currently unavailable.
2. Resolve any service-level issues (e.g., service stopped, masked, or misconfigured) to bring Apache back online.
3. Configure the Apache service on **all** application servers to listen on the custom port `8089`.
4. Ensure the Apache service is running and enabled to start on boot across all app hosts.

## PREREQS
1. SSH access from the Jump Host to all three App Servers (`stapp01`, `stapp02`, `stapp03`).
2. Sudo privileges on the target servers to edit configuration files and manage system services.

## TECH
1. Linux (CentOS/RHEL)
2. Apache HTTP Server (`httpd`)
3. `systemd` Service Management

## STEPS TAKEN
1. SSH'd into each application server sequentially to inspect the `httpd` service status using `systemctl status httpd`.
2. Identified the faulty server (e.g., service was stopped, failed, or the package was missing entirely).
3. If the package was missing, installed it via `sudo yum install httpd -y`. If it was failed, checked `journalctl -xe` or `httpd -t` to identify syntax errors. 
4. Edited the Apache configuration file (`/etc/httpd/conf/httpd.conf`) on all three servers, replacing the default `Listen 80` (or similar) directive with `Listen 8089`.
5. Restarted and enabled the `httpd` service on all three servers to apply the port changes and ensure persistence.

## VERIFICATION STEPS
1. Verify the service is active and running on each server: `sudo systemctl status httpd`.
2. Confirm Apache is actively listening on the correct custom port: `sudo netstat -tulpn | grep 8089`.
3. Check the HTTP response locally on each server: `curl http://localhost:8089`.
4. From the Jump Host, verify remote connectivity to all servers: `curl http://stapp01:8089`, `curl http://stapp02:8089`, and `curl http://stapp03:8089`.

## KEY TAKEAWAYS
1. **Systematic Troubleshooting:** When monitoring tools report a blanket outage, always check the service state first (`systemctl`), followed by the logs (`journalctl`), and finally the configuration syntax (`httpd -t`).
2. **Global Configuration Consistency:** Even if only one server triggered the alert, configuration requirements (like a custom port) must be uniformly applied across the entire cluster to ensure load balancers and upstream services route traffic correctly.

## USEFUL COMMAND FLAGS
1. `httpd -t`: Checks the syntax of the Apache configuration files without restarting the service. Highly recommended before bouncing a production web server.
2. `systemctl unmask`: Sometimes services are "masked" (symlinked to `/dev/null`) preventing them from starting. This command removes the mask.
3. `grep -i listen /etc/httpd/conf/httpd.conf`: A quick way to find the current listening port configuration without opening the file in a text editor.

## WHAT TO WATCH OUT FOR
0. one server might have 'sendmail' or other service overlapping
1. **Multiple Listen Directives:** Make sure you replace the existing `Listen` line rather than just adding a new one. Multiple `Listen` directives for different ports can cause confusion, and duplicate ports will cause the service to fail on startup.
2. **Missing Packages:** The "faulty" server might just not have Apache installed. Always be prepared to run a quick `yum install -y httpd`.
3. **Firewalls:** Though not explicitly mentioned in this specific task prompt, in a real-world scenario, changing an application port requires a corresponding firewall rule update (e.g., `firewall-cmd --add-port=8089/tcp`).

---
## Additional Tips

[](https://github.com/MiqdadProjects/kodekloud-eng-100-days-devops/blob/main/DAY14/task-14-fix-apache-service-port-5003.md#-additional-tips)

- **Check all configuration files**: Look for additional Listen directives in `/etc/httpd/conf.d/*.conf`
- **Firewall considerations**: Ensure port 5003 is allowed if firewall is active
- **SELinux context**: May need to set appropriate SELinux context for non-standard ports
- **Log monitoring**: Check `/var/log/httpd/error_log` for detailed error information
- **Process verification**: Use `ps aux | grep httpd` to verify running processes## 
- SUMMARY CODEBLOCK OF SOLUTION

```bash
# Repeat the following block of commands for EACH application server 
# (stapp01, stapp02, stapp03). Replace 'tony' with 'steve' or 'banner' as needed.

# 1. Connect to the App Server
ssh tony@stapp01

# 2. Ensure Apache is actually installed (resolves the issue if the host is completely missing it)
sudo yum install -y httpd

# 3. Update the Apache configuration to listen on port 8089
# This command searches for any line starting with "Listen " and replaces it with "Listen 8089"
sudo sed -i 's/^Listen .*/Listen 8084/' /etc/httpd/conf/httpd.conf

# 4. (Optional but recommended) Check for configuration syntax errors
sudo httpd -t

# 5. Start the Apache service and enable it to start on boot
sudo systemctl restart httpd
sudo systemctl enable httpd

# 6. Verify it is running on the correct port
sudo netstat -tulpn | grep 8084
sudo ss -tulpn | grep 8084

# 7. Disconnect and move to the next server
exit

```

```

```