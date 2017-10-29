When creating an issue, please first [check if there is already an open issue](https://github.com/openrazer/openrazer/issues?q=is%3Aissue+is%3Aopen+label%3A%22Device+Support%22) for your device and contribute to that discussion. If there isn't, raise a new issue and be sure to include this information:

* The output of:

      lsusb -d 1532: -v

  and

      ls -lah /dev/input/by-id/

* [Read this](https://github.com/openrazer/openrazer/wiki/Reverse-Engineering-USB-Protocol) as we will probably need packet captures later.
* Screenshots of all available options on Razer Synapse.
* And lastly, the product & model number of the device for documentation reasons.