Here is the formatted Markdown file tailored to your requested structure for your GitHub repository.


# Day 013: Linux Network Services - Configure IPtables Firewall

## OBJECTIVE
1. Install `iptables` and its dependencies on all application servers (`stapp01`, `stapp02`, `stapp03`).
2. Secure the Apache service by blocking all incoming traffic on port `3001`.
3. Create an explicit exception to allow traffic on port `3001` exclusively from the Load Balancer host (`stlb01`).
4. Ensure all configured firewall rules persist across system reboots.

## PREREQS
1. SSH access from the Jump Host to all App Servers (e.g., users `tony`, `steve`, `banner`).
2. Sudo privileges on all App Servers to install packages and manage firewall rules.
3. Network visibility to resolve the IP address of the Load Balancer (`stlb01`).

## TECH
1. Linux (CentOS/RHEL)
2. `iptables` / `iptables-services`
3. Network Routing & Security

## STEPS TAKEN
1. SSH'd into each application server individually.
2. Installed the `iptables-services` package, which is required on modern CentOS/RHEL systems to manage persistent iptables rules.
3. Started and enabled the `iptables` service.
4. Dynamically resolved the IP address of the Load Balancer (`stlb01`).
5. Inserted an `iptables` rule at the top of the chain to explicitly ACCEPT incoming TCP traffic on port `3001` from the Load Balancer's IP.
6. Appended a subsequent rule to DROP all other incoming TCP traffic targeting port `3001`.
7. Saved the active `iptables` configuration to the system so it reloads automatically on boot.

## VERIFICATION STEPS
1. List the active rules to ensure the ACCEPT rule appears *before* the DROP rule: `sudo iptables -L -n -v`.
2. From the Jump Host, attempt to reach the app server on port 3001 (this should fail/timeout): `curl http://stapp01:3001`.
3. SSH into the Load Balancer (`stlb01`) and test connectivity to the app server on port 3001 (this should succeed): `curl http://stapp01:3001`.

## KEY TAKEAWAYS
1. **Rule Evaluation Order:** Firewalls process rules sequentially from top to bottom. The moment a rule matches the traffic, the action is taken and no further rules are evaluated. Therefore, specific `ACCEPT` rules must always precede general `DROP` rules.
2. **Persistence:** `iptables` commands manipulate rules in memory only. If the server reboots, the rules are wiped out. Running `service iptables save` is a critical step to write these rules to `/etc/sysconfig/iptables`.

## USEFUL COMMAND FLAGS
1. `iptables -I INPUT`: **I**nserts a rule at the very top of the INPUT chain (highest priority).
2. `iptables -A INPUT`: **A**ppends a rule to the very bottom of the INPUT chain.
3. `-p tcp --dport`: Specifies the **p**rotocol and **d**estination **port**.
4. `-s`: Filters by the **s**ource IP address.
5. `-j ACCEPT / DROP`: Specifies the target action to **j**ump to if the rule matches.

## WHAT TO WATCH OUT FOR
1. **Package Name:** In CentOS/RHEL environments, simply installing `iptables` is not enough; you must install `iptables-services` to get the systemctl daemon and save functionality.
2. **Locking Yourself Out:** Never apply a blanket DROP rule to the entire `INPUT` chain without first explicitly allowing SSH (port 22), or your terminal session will freeze permanently. The commands below target *only* port 3001 to prevent this.
3. **Hardcoded IPs:** While you could ping `stlb01` and manually type its IP into the rule, it is much safer to use a quick script (like `getent hosts`) to grab the IP dynamically. 

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# You must repeat these steps for EACH App Server (stapp01, stapp02, stapp03).
# Example SSH connection to App Server 1:
# ssh tony@stapp01

# 1. Install the iptables-services package
sudo yum install -y iptables-services

# 2. Enable and start the iptables service
sudo systemctl enable iptables
sudo systemctl start iptables

# 3. Dynamically fetch the IP address of the Load Balancer (stlb01)
LBR_IP=$(getent hosts stlb01 | awk '{ print $1 }')

# 4. Insert the ACCEPT rule for the LBR at the top of the INPUT chain
sudo iptables -I INPUT -p tcp -s $LBR_IP --dport 3001 -j ACCEPT

# 5. Append the DROP rule for everyone else for port 3001
sudo iptables -A INPUT -p tcp --dport 3001 -j DROP

# 6. Save the rules to ensure they persist across reboots
# sudo service iptables save
/usr/libexec/iptables/iptables.init save
# 7. Verify the rules were applied correctly (ACCEPT should be above DROP)
sudo iptables -L INPUT -n -v

# Disconnect and repeat for the next app server
# exit

```

```

yum install -y iptables
# Configure firewall rules
iptables -F
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 3004 -s stlb01 -j ACCEPT
iptables -A INPUT -p tcp --dport 3004 -j DROP
iptables -A INPUT -j REJECT --reject-with icmp-host-prohibited

# Save and enable rules
/usr/libexec/iptables/iptables.init save
systemctl restart iptables
systemctl enable iptables

# Verify configuration
iptables -L -n --line-numbers
```