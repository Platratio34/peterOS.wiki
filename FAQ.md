# Frequently Asked Questions

### When installing via the networkInstaller.lua, got `attempted to index global 'pos' (a nil value)` or `attempted to index global 'pgmGet' (a nil value)`

> This error is caused when in installer is run on a computer that is not running PeterOS. The solution is to reboot the computer and run:
> ```console
> osUpdate y
> ```
> and enter the super user password when prompted.