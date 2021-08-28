# Setting up KGDB on a QEMU/KVM Virtual Machine
For GDB to attach to KGDB, the system running KGDB needs to stop the kernel and wait for the debugger to attach. For this reason two separate computers are needed.
To follow the rest of this document you'll need a to setup VirtManager and create a virtual machine with your target OS, For using VirtManager on Ubuntu you can follow https://help.ubuntu.com/community/KVM/VirtManager.

## KGDB Kernel config options
Some operating systems come with the kernel configured enough to use KGDB out of the box. To check this on Ubuntu 21.04 you can look at the kernel config in `/boot/config-$(uname -r)` and ensure that you have `CONFIG_KGDB=y` and `CONFIG_KGDB_SERIAL_CONSOLE=y`. If not or you want to enable the rest of the advised [Kernel config options for kgdb](https://www.kernel.org/doc/html/latest/dev-tools/kgdb.html#kernel-config-options-for-kgdb) or your target OS doesn't provide kernel debug symbols, you'll have to compile the kernel yourself.

## Setting up KGDB with kernel paramaters
Some of the following kernel arguments can be configured after the machine has booted, but a more permanent solution is to add them to the kernel on boot. On Ubuntu you can [permanently add kernel boot paramaters with grub](https://wiki.ubuntu.com/Kernel/KernelBootParameters#Permanently_Add_a_Kernel_Boot_Parameter).
```
kgdboc=ttyS0,115200 kgdbcon nokaslr
```

### [`kgdboc`](https://www.kernel.org/doc/html/latest/dev-tools/kgdb.html#kgdboc-arguments)
`kgdboc` selects the tty device to run KDGB to accept gdb connections from, With your virtual machine we should just be able to configure KGDB over the default console. This is generally `ttyS0`.

### [`nokaslr`](https://www.kernel.org/doc/html/latest/dev-tools/kgdb.html#kernel-parameter-nokaslr)
`nokaslr` disables KASLR which randomizes the virtual address where the kernel image is mapped and tends to confuse gdb when loading symbols.

### [`kgdbcon`](https://www.kernel.org/doc/html/latest/dev-tools/kgdb.html#kernel-parameter-kgdbcon)
`kgdbcon` allows you to see [`printk()`](https://www.kernel.org/doc/html/latest/core-api/printk-basics.html#c.printk) messages in gdb which can be easier for some things.

## Building a debug driver
For the best debugging experience, we'll need to modify `driver/Makefile` to enable debug information (`-g3`) and disable optimizations (`-O0`), this can be done by running:
```
echo "ccflags-y := -Wall -Werror -g3 -O0" >> ./openrazer/driver/Makefile
```
Next, we'll want to ensure that [BTF](https://www.kernel.org/doc/html/latest/bpf/btf.html) generation is working, if not you'll firstly need to get the kernel with debug symbols if you haven't already, On Ubuntu, you can download your version with [Getting -dbgsym.ddeb packages](https://wiki.ubuntu.com/Debug%20Symbol%20Packages#Getting_-dbgsym.ddeb_packages). Then you'll need to make a symlink of it to `vmlinux` in the kernel build directory (`/lib/modules/$(uname -r)/build/vmlinux`) and ensuring we have `pahole` installed.

## Debugging
### On the virtual machine
To debug with gdb you'll need to get a few things from the virtual machine. The kernel that is running `/boot/vmlinuz`, the driver kernel module with debug symbols in this example we'll use `razermouse.ko` and the address of where the driver is loaded, this can be found in `/sys/module/razermouse/sections/.text` once the driver is running. Now, the kernel can be stopped in order to connect gdb, with root privileges this can be done by running `echo g > /proc/sysrq-trigger`.

### On the host
Next we'll need the mounted serial device to connect gdb to, this can be found in the virtual hardware details by selecting the serial device and looking for the source path. Now we have all the items we need we can run the following commands.
```
gdb ./vmlinuz
(gdb) add-symbol-file ./razermouse.ko 0xffffffffc02f3000
(gdb) target remote /dev/pts/2
```
Where `./vmlinuz` is the coppied kernel from the virtual machine, `./razermouse.ko` is the coppied driver with debug symbols from the virtual machine, `0xffffffffc02f3000` is the address in `/sys/module/razermouse/sections/.text` from the virtual machine and finally `/dev/pts/2` is the mounted serial device of the virtual machine. At this point after connecting successfully, gdb will be paused in the core of the kernel, we can use this to add breakpoints that we want to hit in the driver and any other setup. With the default kernel on Ubuntu 21.04 only hardware breakpoints will be triggered, the example below adds a hardware breakpoint on the `razer_raw_event` function which is triggered on every mouse event.
```
(gdb) hbreak razer_raw_event
```
Then you can `continue` and trigger the breakpoint by using the mouse and debug as usual.
