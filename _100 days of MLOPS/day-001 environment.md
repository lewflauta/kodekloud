Here is the formatted Markdown file tailored exactly to your requested structure for your GitHub repository.


# Day 001: MLOps - Setup Python Virtual Environment

## OBJECTIVE
1. Standardize the Python environment for a new ML project on the `controlplane` host.
2. Create a Python virtual environment named `ml-env` in the `/root/code/` directory.
3. Install core Machine Learning libraries: `numpy`, `pandas`, `scikit-learn`, and `matplotlib`.
4. Capture the environment dependencies by generating a `requirements.txt` file.

## PREREQS
1. Access to the `controlplane` host as the `root` user (or a user with write access to `/root/code/`).
2. Python 3 installed on the host machine.
3. The `python3-venv` package installed (often included by default, but sometimes requires separate installation on minimal Linux distributions).

## TECH
1. Python 3
2. Python Virtual Environments (`venv`)
3. Python Package Installer (`pip`)
4. Core ML Libraries (NumPy, Pandas, Scikit-Learn, Matplotlib)

## STEPS TAKEN
1. Ensured the target directory `/root/code/` existed and navigated to it.
2. Utilized the `python3 -m venv` command to initialize the `ml-env` virtual environment.
3. Activated the virtual environment using the `source` command to isolate the shell session's Python context.
4. Used `pip install` to download and install the required machine learning libraries.
5. Executed `pip freeze` and redirected the output to generate the `requirements.txt` file in the project root.

## VERIFICATION STEPS
1. Verify the virtual environment directory was created: `ls -la /root/code/ml-env`.
2. Confirm the environment is active (the path should point to the `ml-env` directory): `which python` or `which pip`.
3. Check that the required packages are installed inside the environment: `pip list`.
4. Verify the requirements file was successfully generated and populated: `cat /root/code/requirements.txt`.

## KEY TAKEAWAYS
1. **Dependency Isolation:** Using virtual environments is a fundamental MLOps practice. It prevents system-wide package conflicts and ensures your ML project uses the exact library versions it was tested against.
2. **Reproducibility:** The `requirements.txt` file is the standard method for locking dependencies in Python. It allows other data scientists or automated CI/CD pipelines to recreate the exact same environment using `pip install -r requirements.txt`.

## USEFUL COMMAND FLAGS
1. `python3 -m venv`: The `-m` flag runs a library module as a script. In this case, it executes the `venv` module to create the environment.
2. `pip freeze`: Outputs installed packages in exactly the format needed for a `requirements.txt` file.
3. `>`: The bash redirection operator. It takes the standard output of a command (like `pip freeze`) and writes it to a file.

## WHAT TO WATCH OUT FOR
1. **Activation State:** It is very common to forget to activate the environment before installing packages. If you omit the `source /root/code/ml-env/bin/activate` step, `pip` will install the ML libraries globally on the host, defeating the purpose of the exercise.
2. **Pip Upgrades:** Virtual environments often come with an older version of `pip`. While not strictly required for this task, it is best practice to run `pip install --upgrade pip` immediately after activation to avoid installation warnings.

---

## SUMMARY CODEBLOCK OF SOLUTION

```bash
# 1. Ensure the code directory exists
mkdir -p /root/code/

# 2. Change to the target directory
cd /root/code/

# 3. Create the Python virtual environment named 'ml-env'
python3 -m venv ml-env

# 4. Activate the virtual environment
source ml-env/bin/activate

# 5. (Optional but recommended) Upgrade pip
pip install --upgrade pip

# 6. Install the required Machine Learning libraries
pip install numpy pandas scikit-learn matplotlib

# 7. Generate the requirements.txt file
pip freeze > /root/code/requirements.txt

# 8. (Optional) Deactivate the environment when finished
# deactivate

```

```

```