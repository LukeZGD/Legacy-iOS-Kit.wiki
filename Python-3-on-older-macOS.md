Python 3 is required to run **TrollRestore** and **SundanceInH2A**.

- **macOS 11 Big Sur and older:** Python 3 is generally not included with macOS and must be installed separately.
- **macOS 12 Monterey and newer:** Installing **Xcode Command Line Tools** also installs Python 3. You can still follow the steps below if you prefer to install a newer version (e.g., Python 3.15).

### 1. Check if Python 3 is installed

Open **Terminal** and run:

```sh
python3 --version
```

- If the output shows a version number (e.g., `Python 3.11.9`), Python 3 is already installed.
  - If you installed Python from the official Python website, you should still complete the certificate installation step below.
- If you see `python3: command not found`, Python 3 is not installed or is not available in your PATH.

### 2. Download and install Python 3

Download Python 3 from the [official Python website](https://www.python.org).

**Recommended versions based on your macOS version:**

- **macOS 10.11 El Capitan - 10.12 Sierra:** [Python 3.11.9](https://www.python.org/ftp/python/3.11.9/python-3.11.9-macos11.pkg)
- **macOS 10.13 High Sierra - 10.14 Mojave:** [Python 3.13.17](https://www.python.org/ftp/python/3.13.17/python-3.13.17-macos11.pkg)
- **macOS 10.15 Catalina and newer:** Install the latest available Python 3 release.

### 3. Install Python certificates

After installing Python, open **Finder**, go to **Applications**, and open the **Python 3.x** folder corresponding to the version you installed.

Double-click **Install Certificates.command** to install the required certificates.

**This step is required. Do not skip it.**
