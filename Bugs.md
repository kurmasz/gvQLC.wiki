
# No way to avoid running setup
 
There doesn't appear to be any way to avoid running `setup-and-run`.  In theory, 
you should be able to run `extest` once everything is set up. But it doesn't work.
The problem is that `extest` doesn't correctly pass `EXTENSION_DEV_PATH` to the test runner.
(See https://github.com/redhat-developer/vscode-extension-tester/issues/2023)


# No way to open folders when running in Linux without root access

In order for certain commands like `openResources` to work in Linux, either
* /tmp/test-resources/VSCode-linux-x64/chrome-sandbox needs to run with `setuid root`, or 
* `codeUtil.js` in `vscode-extension-tester` needs to set the `--no-sandbox` flag.
If you are an environment (like our student Linux lab) without `sudo` privileges, `setuid` is not an option.
(See https://github.com/redhat-developer/vscode-extension-tester/issues/2050.)
