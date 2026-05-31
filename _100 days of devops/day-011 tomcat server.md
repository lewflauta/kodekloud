Here is the formatted Markdown file ready for your GitHub repository.

Markdown

# Day 011: Linux Bash Scripts - Install and Configure Tomcat Server

## OBJECTIVE
1. Install an Apache Tomcat application server on App Server 3 (stapp03).
2. Modify the Tomcat configuration to listen on custom port 5001 instead of the default 8080.
3. Deploy a provided Java web application (`ROOT.war`) so that it serves directly from the base URL.

## PREREQS
1. SSH access to the Jump Host.
2. Network connectivity and SSH access from the Jump Host to App Server 3.
3. `sudo` privileges on App Server 3 to install packages and manage services.

## TECH
1. Linux (CentOS/RHEL)
2. Apache Tomcat / Java
3. Secure Copy Protocol (`scp`)

## STEPS TAKEN
1. Transferred the `ROOT.war` file from the Jump Host's `/tmp` directory to the `/tmp` directory on App Server 3 using `scp`.
2. Connected to App Server 3 via SSH.
3. Installed the Apache Tomcat package using the system's package manager, which also resolves necessary Java dependencies.
4. Edited the Tomcat `server.xml` configuration file to update the HTTP connector port from `8080` to `5001`.
5. Navigated to Tomcat's `webapps` directory and removed the default `ROOT` folder to prevent conflicts.
6. Copied the transferred `ROOT.war` file into the `webapps` directory. 
7. Started and enabled the Tomcat service so the application is deployed and persists across reboots.

## VERIFICATION STEPS
1. Verify the Tomcat service is actively running: `sudo systemctl status tomcat`.
2. Check if the port is actively listening: `netstat -tulpn | grep 5001`.
3. Test the deployment locally on the app server: `curl http://localhost:5001`.
4. Test the deployment using the hostname: `curl http://stapp03:5001`.

## KEY TAKEAWAYS
1. **Base URL Deployment:** In Tomcat, deploying a web application as `ROOT.war` automatically maps it to the root context path (`/`), allowing it to be accessed directly at the base URL without an additional path (e.g., `http://server:port/` instead of `http://server:port/appname/`).
2. **Port Configuration:** Tomcat's primary configurations, including connector ports, are managed inside the `server.xml` file.

## USEFUL COMMAND FLAGS
1. `sed -i`: Edits files in-place, allowing for quick string replacements inside configuration files without opening a text editor.
2. `rm -rf`: Recursively and forcefully removes directories and their contents. Use with extreme caution.
3. `systemctl enable --now`: A helpful shortcut flag that starts the service immediately while also setting it to start on boot.

## WHAT TO WATCH OUT FOR
1. **Default ROOT Folder:** If you do not delete or rename the default `ROOT` folder inside `/var/lib/tomcat/webapps/` before copying `ROOT.war`, Tomcat may not unpack your new application correctly. 
2. **Permissions:** Ensure the `ROOT.war` file has appropriate read permissions for the `tomcat` user after being copied to the `webapps` directory.
3. **Firewall Rules:** In some environments, port 5001 might be blocked by `firewalld` or `iptables` and must be opened. (Typically not an issue in standard KodeKloud tasks unless specifically noted).

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# 1. From the Jump Host, copy the WAR file to App Server 3 (replace 'banner' with the correct user if different)
scp /tmp/ROOT.war banner@stapp03:/tmp/

# 2. SSH into App Server 3
ssh banner@stapp03

# 3. Install Tomcat (Java will be installed automatically as a dependency)
sudo yum install -y tomcat

# 4. Update the Tomcat configuration to use port 5001 instead of 8080
sudo sed -i 's/port="8080"/port="5001"/g' /etc/tomcat/server.xml

# 5. Remove the default ROOT webapp to prepare for the custom deployment
sudo rm -rf /var/lib/tomcat/webapps/ROOT

# 6. Move the custom ROOT.war into the webapps directory
sudo cp /tmp/ROOT.war /var/lib/tomcat/webapps/

# 7. Start and enable the Tomcat service
sudo systemctl enable --now tomcat

# 8. Verify the deployment (wait a few seconds for Tomcat to unpack the WAR and start)
sleep 5
curl http://stapp03:5001
````