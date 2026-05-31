# Day 012: Linux Network Services - Troubleshoot Apache

## OBJECTIVE
1. Diagnose and resolve an unreachable Apache service issue on App Server 3 (`stapp03`).
2. Ensure the Apache service is listening on the correct custom port (3001).
3. Ensure network firewalls are configured to allow traffic on port 3001.
4. Verify the web server is accessible from the jump host without altering the existing `index.html` file.

## PREREQS
1. SSH access to the Jump Host.
2. SSH access from the Jump Host to App Server 3 (e.g., using the `banner` user).
3. Sudo privileges on App Server 3 to manage services, edit configuration files, and adjust firewall rules.

## TECH
1. Linux (CentOS/RHEL)
2. Apache HTTP Server (`httpd`)
3. Network Troubleshooting Tools (`telnet`, `netstat`, `curl`)
4. Firewall Management (`firewalld` / `iptables`)

## STEPS TAKEN
1. Connected to App Server 3 via SSH from the jump host.
2. Used `netstat` and `systemctl status httpd` to identify the root cause of the service failure (e.g., service stopped or listening on the wrong port).
3. Edited the Apache configuration file (`/etc/httpd/conf/httpd.conf`) to ensure the `Listen` directive was correctly set to `3001`.
4. Started and enabled the `httpd` service to apply the configuration changes.
5. Added a firewall rule to explicitly allow inbound TCP traffic on port 3001, ensuring it wouldn't be blocked by host-level security.
6. Reloaded the firewall to apply the new rules dynamically.

## VERIFICATION STEPS
1. Verify the Apache service is actively running locally: `sudo systemctl status httpd`.
2. Check that the server is actively listening on the correct port: `sudo netstat -tulpn | grep 3001`.
3. Disconnect from App Server 3 and return to the jump host.
4. Test the port connectivity from the jump host: `telnet stapp03 3001`.
5. Test the HTTP response from the jump host: `curl http://stapp03:3001`.

## KEY TAKEAWAYS
1. **Multi-layer Troubleshooting:** When a network service is unreachable, you must check three main layers: is the service running, is it configured to listen on the right port/IP, and is the firewall allowing traffic through that port?
2. **Persistent Changes:** Always enable services (`systemctl enable`) and use the `--permanent` flag for firewall rules so your fixes survive a system reboot.

## USEFUL COMMAND FLAGS
1. `netstat -tulpn`: Displays active TCP (`-t`) and UDP (`-u`) connections, showing listening ports (`-l`), the associated program/PID (`-p`), and numerical addresses (`-n`).
2. `sed -i`: Allows for inline text replacement within a file, which is much faster than opening `vi` or `nano` for a single-line configuration change.
3. `firewall-cmd --permanent --add-port`: Safely opens a specific port in the firewall permanently without compromising other security settings.

## WHAT TO WATCH OUT FOR
1. **The index.html File:** The task explicitly warns not to touch `index.html`. Even opening and saving it without changes could alter the timestamp and fail the automated validation. 
2. **Multiple Listen Directives:** Ensure there aren't multiple conflicting `Listen` lines in `httpd.conf`. The script below dynamically searches for the existing `Listen` line and updates it to `3001`.
3. **Firewall Backend:** Most KodeKloud App Servers use `firewalld`, but if it is missing, you may need to fall back to `iptables` (e.g., `sudo iptables -I INPUT -p tcp --dport 3001 -j ACCEPT`). The solution below uses the standard `firewalld` approach.

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# 0. Find which server is out
curl http://stapp02:5031
# 1. SSH into afected server from the Jump Host (assuming user 'banner')
ssh banner@stapp03
systemctl status httpd


# 2. Update the Apache configuration to listen on port 3001
# This finds any existing 'Listen [port]' line and replaces it with 'Listen 3001'
sudo sed -i 's/^Listen .*/Listen 8084/' /etc/httpd/conf/httpd.conf

# 3. Start the Apache service and enable it to run on boot
sudo systemctl restart httpd
sudo systemctl enable httpd

# 4. Verify locally that the service is listening on port 3001
sudo netstat -tulpn | grep 8084

# 5. Open port 3001 in the firewall and reload the configuration
sudo firewall-cmd --zone=public --permanent --add-port=3001/tcp
sudo firewall-cmd --reload

# 6. Exit back to the jump host
exit

# 7. Verify the fix from the jump host
curl http://stapp03:3001




[tony@stapp01 ~]$ sudo ss -tulpn | grep 5003
[tony@stapp01 ~]$ sudo chown -R root:root /var/log/httpd
[tony@stapp01 ~]$ sudo chmod 755 /var/log/httpd
[tony@stapp01 ~]$ sudo systemctl reset-failed httpd
[tony@stapp01 ~]$ sudo systemctl start httpd
[tony@stapp01 ~]$ systemctl status httpd