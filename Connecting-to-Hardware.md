When you first connect to hardware to your computer, you will need to create some `udev` rules to allow everything to connect smoothly.

Do this by creating a file in `/etc/udev/rules.d`:
```bash
$ sudo vi /etc/udev/rules.d/45-stm32-dev.rules
```

And add the following to the file before writing and quitting (`:wq`):
```bash
# DFU (Internal bootloader for STM32 MCUs)
ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}=="5740", ATTRS{idProduct}=="df11", MODE="0664", GROUP="plugdev", ENV{ID_MM_DEVICE_IGNORE}="1"
ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="df11", MODE="0664", GROUP="plugdev", ENV{ID_MM_DEVICE_IGNORE}="1"

# STLink v2
ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3748", MODE="660", GROUP="plugdev", TAG+="uaccess"
```

You may need to change the `idProduct` or `idVendor` for your specific board. You can find this ids through typing the following command and then plugging your board in and out repeatedly until the ids appear:
```bash
$ udevadm monitor --environment --udev | grep 'ID_MODEL_ID\|ID_VENDOR_ID'
```
Once the rules are setup coorectly, reload your rules:
```bash
$ udevadm control --reload-rules && udevadm trigger
```

Make sure the group you assigned these devices to is one you are a part of either by changing `plugdev` to your user's group, or by adding your user to the `plugdev` group:

```bash
$ sudo usermod -a -G plugdev <username>
```
**Note**: When changing users and groups, you will have to at least logout and back in before changes take place.

You can type `groups` at the terminal to see which groups you are a part of.

---------------------------------

If you see your `ttyUSB` device appear and immediately disappear from `lsusb` when you plug in your flight controller via USB, chances are that `NetworkManager` thinks your board is a GSM modem and hands it off to the `ModemManager` daemon. In order to prevent this, your device needs to be blacklisted from `ModemManager` so that it won't take control of the device. That is the purpose of the `ENV{ID_MM_DEVICE_IGNORE}="1"` attribute in the `udev` rules above. If this still doesn't work, you can issue the following command to disable the `ModemManager` service:

```bash
$ sudo systemctl stop ModemManager.service
```

If your system lacks the systemctl command, use any equivalent command that works on your system to disable services. You can likely add your device ID to a blacklist configuration file to stop ModemManager from touching the device, if you need it for cellural networking, but that is beyond the scope of cleanflight documentation.