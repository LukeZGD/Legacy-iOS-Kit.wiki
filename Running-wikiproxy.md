### Checking for Python 3 on older macOS

Python 3 is required to run wikiproxy.

- If you are on **macOS 11 Big Sur or older**, Python 3 is likely **not** installed on your system.
- If you are on **macOS 12 Monterey or newer**, installing **Xcode Command Line Tools** includes Python 3, so the installation steps below are usually unnecessary.

1. Open **Terminal** and run:

   ```sh
   python3 --version
   ```

   - If it prints a version such as `Python 3.11.9`, Python 3 is already installed. You should still complete the certificate installation step below if you installed Python from the official website.

2. If you instead see:

   ```text
   python3: command not found
   ```

   download and install Python 3:

   https://www.python.org/ftp/python/3.11.9/python-3.11.9-macos11.pkg

   > **Note:** Python 3.11.9 is the newest official Python release that supports macOS 10.11 El Capitan.

3. After installing Python, open **Applications**, open the **Python 3.11** folder, then double-click **Install Certificates.command**.


---

### Running wikiproxy manually

Legacy iOS Kit automatically uses wikiproxy when firmware keys are needed, so these steps are only required if you want to run wikiproxy manually (for example, when using another application that requires firmware keys).

**Do not run wikiproxy separately if you are going to be using Legacy iOS Kit.**

1. Install wikiproxy:

   ```sh
   python3 -m pip install git+https://github.com/m1stadev/wikiproxy.git
   ```

   Alternatively, if you have `pipx` installed:

   ```sh
   pipx install git+https://github.com/m1stadev/wikiproxy.git
   ```

- **Note:** If you are using **Python 3.8 or 3.9**, or are running macOS 10.11 El Capitan, replace `m1stadev` with `LukeZGD` in the commands above. 
    - The `LukeZGD` fork provides compatibility with older Python versions and legacy versions of macOS.
    - The `LukeZGD` fork is compatible with Python versions 3.8 to 3.13.

2. Start wikiproxy:

   ```sh
   wikiproxy
   ```

   If the command is not found, run:

   ```sh
   source ~/.profile
   ```

   If it is still not found, run it directly:

   ```sh
   ~/.local/bin/wikiproxy
   ```

3. Leave wikiproxy running in that Terminal window, then start **Legacy iOS Kit** in a **separate Terminal window** (right-click the Terminal icon in the dock/panel and choose **New Window**).