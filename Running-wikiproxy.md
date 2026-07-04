- There are some cases that you may need to run wikiproxy for firmware keys, the most common is for restoring iOS betas.
- Make sure that you have Python 3 installed to follow these steps.
    - For users macOS 11 Big Sur and older, check if you have Python 3 installed by running this command: `python3 --version`
    - If you see the 'python3: command not found' error, download and install Python 3 here: https://www.python.org/ftp/python/3.11.9/python-3.11.9-macos11.pkg
    - This is the latest version of Python 3 that will run on as low as 10.11 El Capitan.
- Note: This is mostly no longer needed as Legacy iOS Kit automatically uses wikiproxy for firmware keys, but the steps below could still be useful for other use cases and applications.

---

1. To install wikiproxy, use this command: `python3 -m pip install git+https://github.com/LukeZGD/wikiproxy.git`
    - It is recommended to `pipx` installed, then you can install wikiproxy using that: `pipx install git+https://github.com/m1stadev/wikiproxy.git`
1. To run wikiproxy, use this command: `wikiproxy`
    - If this does not work, run `source ~/.profile` to attempt correcting $PATH
    - If this still does not work, use this command instead: `~/.local/bin/wikiproxy`
1. Keep wikiproxy running in this terminal window. Run Legacy iOS Kit **in another Terminal window** (right-click Terminal icon to create a new window)