- There are some cases that you may need to run wikiproxy for firmware keys, the most common is for restoring iOS betas.
- Make sure that you have Python 3 installed to follow these steps.
- Note: This is mostly no longer needed as Legacy iOS Kit automatically uses wikiproxy for firmware keys, but the steps below could still be useful for other use cases and applications.

---

1. To install wikiproxy, use this command: `python3 -m pip install git+https://github.com/m1stadev/wikiproxy.git`
    - If the above command does not work, try this: `python3 -m pip install --user --break-system-packages git+https://github.com/m1stadev/wikiproxy.git`
    - If you have `pipx` installed, you can install wikiproxy using that: `pipx install git+https://github.com/m1stadev/wikiproxy.git`
1. To run wikiproxy, use this command: `wikiproxy`
    - If this does not work, run `source ~/.profile` to attempt correcting $PATH
    - If this still does not work, use this command instead: `~/.local/bin/wikiproxy`
1. Keep wikiproxy running in this terminal window. Run Legacy iOS Kit **in another Terminal window** (right-click Terminal icon to create a new window)