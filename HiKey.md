# Flash Emmc

1. Download those files in a linux machine
```
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/bootloader/ptable-linux-8g.img
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/bootloader/fip.bin
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/bootloader/nvme.img
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/hikey-boot-linux-20160629-120.uefi.img.gz
wget http://builds.96boards.org/releases/reference-platform/debian/hikey/16.06/hikey-rootfs-debian-jessie-alip-20160629-120.emmc.img.gz
```
2. Connect link 5-6 and boot the board into fastboot mode.

3. From a Linux machine we flash the board using fast boot
3.1 Install fastboot if isnot alredy installed
```
$sudo apt-get install android-tools-fastboot
```
3.2 Connect USB cable to the main microusb to the board and the computer
3.3 List fastboot devices
```
$ sudo fastboot devices -l
(de82318	fastboot)
```
3.4 Uncompress and flash files in this order
```
$ gunzip *.img.gz
$ sudo fastboot flash ptable ptable-linux-8g.img
$ sudo fastboot flash fastboot fip.bin
$ sudo fastboot flash nvme nvme.img
$ sudo fastboot flash boot hikey-boot-linux-20160629-120.uefi.img
$ sudo fastboot flash system hikey-rootfs-debian-jessie-alip-20160629-120.emmc.img
```
4. Disconnect the usb cable 
5. reboot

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

Warning!! Never ever make sudo apt-get upgrade!!

Change with the right day month and hour
```
$ sudo dpkg-reconfigure tzdata (UI to select time region)
$ hwclock --set --date "8/4/2017 23:10:45"
$ sudo apt-get install ntp
$ sudo dpkg-reconfigure ntp
$ ntpq -p
```
If everything is fine, last command should show the online servers connected to update the clock
And then isntall and enable ssh
```
$ sudo apt.get install ssh
$ sudo systemctl enable ssh
$ sudo systemctl start ssh
```
You should be able to access ssh now

# Still to verify and simplify
```
___gpio libs___
sudo apt-get install libsoc-dev
sudo apt-get install libmraa-dev libupm-dev

__fix __
https://github.com/jackmitch/libsoc/blob/master/contrib/board_files/hikey.conf

______________libsoc________________
sudo apt-get install python-dev
sudo apt-get install build-essential, autoconf, libtool-bin and pkg-config, automake
git clone https://github.com/jackmitch/libsoc.git
cd libsoc
autoreconf -i
./configure -enable-python -disable-debug -enable-board=hikey


___________BT__________-
sudo apt-get install Bluetooth
sudo service bluetooth status
sudo hcitool dev
sudo apt-get install joystick




sudo apt-get install python-pip bluetooth libbluetooth-dev bluez-tools bluez
sudo pip install pybluez bluetooth




_______________GPIO__________________
git clone https://github.com/96boards/96BoardsGPIO.git
cd 96BoardsGPIO

en lib/gpio.c
change 
  gpio *g = libsoc_gpio_request(gpio_id, LS_SHARED);
for
  gpio *g = libsoc_gpio_request(gpio_id, LS_GPIO_SHARED);

./autogen.sh && ./configure
make && sudo make install

sudo ldconfig
```
