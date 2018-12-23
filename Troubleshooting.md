# Troubleshooting Guide

The most common issues are listed below. Please check if that fixes your issue before opening an issue!

**Also, please reboot and check if the issues persist.**

----------------

## Logs
* Kernel module log: `dmesg`
* razer_mount log: `sudo journalctl -b | grep -i razer_mount`
* Daemon log: `~/.local/share/openrazer/logs/razer.log`

----------------

## Kernel Headers
If you get a similar message when running `sudo dkms install openrazer-driver/1.0.0`, please install the kernel headers for your running kernel. After they are installed they have to be available at `/lib/modules/$(uname -r)/build` otherwise dkms won't find them.
```
Error! echo
Your kernel headers for kernel 4.9.0-kali3-amd64 cannot be found at
/lib/modules/4.9.0-kali3-amd64/build or /lib/modules/4.9.0-kali3-amd64/source.
```

----------------

## plugdev
The driver/daemon requires the current user to be in the group `plugdev`. You will get an error message while running `openrazer-daemon -Fv` to indicate that (`User is not a member of the plugdev group`). To fix it, please run `sudo gpasswd -a <YOUR-USER> plugdev` and reboot.

----------------

## Secure Boot
If you get one of the following errors when running `sudo modprobe razerkbd` (`modprobe: ERROR: could not insert 'razerkbd': Required key not available` or `modprobe: ERROR: could not insert 'razerkbd': Operation not permitted`), then the kernel doesn't allow the loading of an unsigned module because Secure Boot is enabled.

The easiest solution is disabling Secure Boot in the BIOS/UEFI. The complicated solution is signing the built kernel modules, so that the kernel accepts them. See [#98](https://github.com/openrazer/openrazer/issues/98) or just use your favorite search engine.
