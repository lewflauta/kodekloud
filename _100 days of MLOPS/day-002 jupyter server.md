
# Day 002: MLOps - Troubleshoot and Configure JupyterLab Server

## OBJECTIVE
1. Diagnose and fix the misconfigured `jupyter_lab_config.py` file to meet specific network and path requirements.
2. Ensure the JupyterLab server binds to `0.0.0.0` (all interfaces) instead of localhost, allowing the lab proxy to route traffic to it.
3. Configure the server to listen on port `8888`.
4. Set the notebook root directory to `/root/notebooks/` and ensure this directory exists on the filesystem.
5. Successfully start the JupyterLab server in the background from the existing virtual environment.

## PREREQS
1. A pre-existing Python virtual environment located at `/root/code/ml-env/`.
2. A pre-generated JupyterLab configuration file located at `/root/code/jupyter_lab_config.py`.
3. Root or sudo privileges to create directories and run services on required ports.

## TECH
1. Python / JupyterLab
2. Bash Scripting
3. Linux Networking & File Management

## STEPS TAKEN
1. Created the missing notebook root directory (`/root/notebooks/`) using `mkdir`.
2. Inspected the configuration file at `/root/code/jupyter_lab_config.py` using `cat` or a text editor like `nano` or `vi`.
3. Modified the configuration file to update the `ip`, `port`, and `root_dir` variables. (Note: JupyterLab configs use either `c.ServerApp` or `c.NotebookApp` depending on the version; appending to the end of the file safely overrides previous declarations).
4. Activated the Python virtual environment using the `source` command.
5. Started the JupyterLab server in the background using the provided command and flags.

## VERIFICATION STEPS
1. Verify the process is running in the background: `ps aux | grep jupyter`.
2. Check that the server is actively listening on port 8888 on all interfaces: `netstat -tulpn | grep 8888`.
3. Click the "Jupyter" UI button at the top of the KodeKloud lab interface to ensure it successfully opens the notebook environment.

## KEY TAKEAWAYS
1. **Host Binding:** Binding a service to `127.0.0.1` (localhost) means it will *only* accept connections originating from the same machine. In cloud and containerized environments (like KodeKloud's proxy setup), services must typically be bound to `0.0.0.0` to be reachable externally.
2. **Configuration Overrides:** Python-based config files evaluate top-to-bottom. If you are ever unsure about a regex replacement in a configuration script, appending the correct variable assignments to the very bottom of the file is a foolproof way to enforce your desired state.

## USEFUL COMMAND FLAGS
1. `--allow-root`: By default, JupyterLab refuses to run as the `root` user for security reasons. This flag forcefully bypasses that restriction.
2. `--no-browser`: Prevents Jupyter from attempting to open a web browser locally on the server (which would fail or hang in a headless terminal environment).
3. `&`: Appending an ampersand to the end of a bash command detaches the process from the standard input, allowing it to run in the background so you get your terminal prompt back.

## WHAT TO WATCH OUT FOR
1. **Missing Directories:** JupyterLab will immediately crash on startup if the directory specified in `root_dir` (or `notebook_dir`) does not exist on the disk.
2. **Foreground vs Background:** If you omit the `&` at the end of the start command, JupyterLab will take over your terminal. If you press `Ctrl+C` to get your prompt back, you will accidentally kill the server. 
3. **Virtual Environment Context:** You *must* activate the virtual environment before running the `jupyter lab` command, otherwise the system will not know where the Jupyter binary is installed.

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# 1. Create the missing notebook directory
mkdir -p /root/notebooks/

# 2. Fix the Jupyter configuration file
# We append the correct settings to the end of the file to ensure they take precedence
cat << 'EOF' >> /root/code/jupyter_lab_config.py

# --- Appended Fixes ---
c.ServerApp.ip = '0.0.0.0'
c.ServerApp.port = 8888
c.ServerApp.root_dir = '/root/notebooks/'

# Fallback for older Jupyter versions
c.NotebookApp.ip = '0.0.0.0'
c.NotebookApp.port = 8888
c.NotebookApp.notebook_dir = '/root/notebooks/'
EOF

# 3. Activate the virtual environment
source /root/code/ml-env/bin/activate

# 4. Start JupyterLab in the background
jupyter lab --config=/root/code/jupyter_lab_config.py --allow-root --no-browser &

# 5. (Optional) Check if the service is listening correctly
sleep 3
netstat -tulpn | grep 8888

```
---
A teammate has configured a JupyterLab server for the xFusionCorp Industries data science team, but the server does not behave correctly. Inspect the configuration, diagnose the issues, and start the server.

    JupyterLab is already installed in the virtual environment at /root/code/ml-env/. The team's configuration file is at /root/code/jupyter_lab_config.py and is visible in the file explorer.

    When JupyterLab is started, the Jupyter UI button at the top of the lab must open the notebook interface.

    For this to work, the running server must meet the following requirements:
        it listens on port 8888;
        it binds on 0.0.0.0 (the lab proxy cannot reach a server that is only bound on 127.0.0.1);
        the notebook root directory is /root/notebooks/, and that directory exists on disk.

    Open the configuration file, identify every setting that prevents the requirements above from being met, and correct it. Create any missing directories.

    Start JupyterLab from the virtual environment using the corrected configuration:

   source /root/code/ml-env/bin/activate
   jupyter lab --config=/root/code/jupyter_lab_config.py --allow-root --no-browser &

Make sure JupyterLab is running before using the button at the top of the lab.

