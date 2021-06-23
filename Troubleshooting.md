# Troubleshooting Guide

The most common issues are listed below. Please check if that fixes your issue before opening an issue!

## OpenRazer Version

Please make sure the device you're using is actually supported in the stable version of OpenRazer. Check that the device ID is listed at https://github.com/openrazer/openrazer/tree/stable#openrazer and you have the latest release installed.

To list your device's ID:

    lsusb | grep 1532

**Also, please reboot and check if the issues persist.**

----------------

## Logs
* Kernel module log: 

      dmesg

* razer_mount log: 

      sudo journalctl -b | grep -i razer_mount

* Daemon log: 

      cat ~/.local/share/openrazer/logs/razer.log

----------------

## Kernel modules (building)

You can check if the kernel modules build properly with the following command (replace `$version` with the version of OpenRazer you have installed, e.g. `2.5.0`)

    sudo dkms install openrazer-driver/$version


✅ If the output is e.g.

> ```
> Module openrazer-driver/2.5.0 already installed on kernel 5.2.0-arch2-1-ARCH/x86_64
> ```

then the kernel modules are built properly.

⚠️ If you have multiple kernels installed, make sure the driver is built for the correct kernel version. Confirm this with:

    uname -r
    sudo dkms status

⛔ If the output is e.g.

> ```
> Creating symlink /var/lib/dkms/openrazer-driver/2.5.0/source ->
>                  /usr/src/openrazer-driver-2.5.0
>
> DKMS: add completed.
> Error! echo
> Your kernel headers for kernel 5.2.0-arch2-1-ARCH cannot be found at
> /usr/lib/modules/5.2.0-arch2-1-ARCH/build or /usr/lib/modules/5.2.0-arch2-1-ARCH/source.
> ```

then you don't have the kernel headers for your current kernel installed. 

* On **Arch Linux** (+ derivatives), the kernel headers aren't a hard dependency of the [`dkms` package](https://wiki.archlinux.org/index.php/Dynamic_Kernel_Module_Support) because you can install different kernel flavors that have separate header packages. On Arch Linux you will probably have to install `linux-headers`. Manjaro packages their kernel by version so for example, for the 4.19 kernel, install the package `linux419-headers`. 
* On **Fedora**, you are likely missing the `kernel-devel` package.
* On **Ubuntu**, this is usually `linux-headers-generic` or `linux-headers-generic-hwe-20.04` (HWE).


## Kernel modules (loading)
You can try loading the kernel module built by DKMS with

    sudo modprobe razerkbd


✅ No output indicates success.

⛔ If this fails with
> ```
> modprobe: ERROR: could not insert 'razerkbd': Required key not available
> ```
or
> ```
> modprobe: ERROR: could not insert 'razerkbd': Operation not permitted
> ```
then the kernel doesn't allow the loading of an unsigned module because Secure Boot is enabled.

The easiest solution is disabling Secure Boot in the BIOS/UEFI. The complicated solution is signing the built kernel modules, so that the kernel accepts them. See [#98](https://github.com/openrazer/openrazer/issues/98) or just use your favorite search engine.

## Daemon

The OpenRazer daemon will refuse to start, if the current user isn't in the `plugdev` group which is needed to give your user permissions to access to sysfs files provided by the kernel modules. You will either see this in `~/.local/share/openrazer/logs/razer.log` or when you start the daemon with `openrazer-daemon -Fv` in the terminal.

If you get the message `Unable to lock on the pidfile.` it means, that the daemon is already running.

To fix this error, please run this command and reboot:

    sudo gpasswd -a $USER plugdev

