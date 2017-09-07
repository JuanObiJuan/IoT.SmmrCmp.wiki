# Flash Emmc using fastboot

1. Download those files in a linux machine
```
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/bootloader/ptable-linux-8g.img
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/bootloader/fip.bin
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/bootloader/nvme.img
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/hikey-boot-linux-20160629-120.uefi.img.gz
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/hikey-rootfs-debian-jessie-alip-20160629-120.emmc.img.gz
```
2. Connect link 5-6 and boot the board into fastboot mode.

3. Install fastboot (in a linux machine) if is not already installed
```
$sudo apt-get install android-tools-fastboot
```
4 Connect through USB cable your linux machine to the board using the main microusb (not the uart)

5 List fastboot devices in your machine
```
$ sudo fastboot devices -l
(de82318	fastboot)
```
6 Uncompress and flash files in this order
```
$ gunzip *.img.gz
$ sudo fastboot flash ptable ptable-linux-8g.img
$ sudo fastboot flash fastboot fip.bin
$ sudo fastboot flash nvme nvme.img
$ sudo fastboot flash boot hikey-boot-linux-20160629-120.uefi.img
$ sudo fastboot flash system hikey-rootfs-debian-jessie-alip-20160629-120.emmc.img
```
7. Disconnect the usb cable 
8. Reboot

# Set Wireless connection
The simples way is using the console UI guide and connected using the uart
```
$ nmtui
```

# Enable ssh
To make ssh work we need also set on time the clock
```
$ sudo apt-get update
```

Warning!! Using the OS distribution by default apt-get break the OS

Change with the right day month and hour
```
$ sudo dpkg-reconfigure tzdata
$ hwclock --set --date "8/4/2017 23:10:45"
$ sudo apt-get install ntp
$ sudo dpkg-reconfigure ntp
$ ntpq -p
```
If everything went fine, last command should show the online servers connected to update the clock
And then install and enable ssh
```
$ sudo apt-get install ssh
$ sudo systemctl enable ssh
$ sudo systemctl start ssh
```
You should be able to access ssh now

# Install GPIO libraries
```
sudo apt-get install libsoc-dev
sudo apt-get install libmraa-dev libupm-dev
```

# Fix
```
https://github.com/jackmitch/libsoc/blob/master/contrib/board_files/hikey.conf
```
# Build libsoc
```
sudo apt-get install python-dev
sudo apt-get install build-essential, autoconf, libtool-bin and pkg-config, automake
git clone https://github.com/jackmitch/libsoc.git
cd libsoc
autoreconf -i
./configure -enable-python -disable-debug -enable-board=hikey
```

# Install bluetooth
```
sudo apt-get install Bluetooth
sudo service bluetooth status
sudo hcitool dev
sudo apt-get install joystick
sudo apt-get install python-pip bluetooth libbluetooth-dev bluez-tools bluez
sudo pip install pybluez bluetooth
```

# Fix GPIO Control
```
git clone https://github.com/96boards/96BoardsGPIO.git
cd 96BoardsGPIO
```

- Edit lib/gpio.c and change:
``` 
  gpio *g = libsoc_gpio_request(gpio_id, LS_SHARED);
```
for
```
gpio *g = libsoc_gpio_request(gpio_id, LS_GPIO_SHARED);
```
and then
```
./autogen.sh && ./configure
make && sudo make install
sudo ldconfig
```
