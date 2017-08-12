### System for this help is Raspbian Jessie Lite
wget https://downloads.raspberrypi.org/raspbian_lite_latest
and flash the image to a SD card

### Put inside the root sdcard an empty file with filename ssh

### Put inside an UNIX file called wpa_supplicant.conf with the wireless network info to connect
network={
    ssid="TheWIFISSIDNAME"
    psk="thepassword"
    key_mgmt=WPA-PSK
}

### Running process

sudo ps -a

### Provessor achiechture

uname -m


`### Update apt-get and install some tools`
sudo apt-get update
sudo apt-get install ssh git vim screen

### Activate ssh service
sudo systemctl enable ssh
sudo systemctl start ssh

### Geth

wget https://gethstore.blob.core.windows.net/builds/geth-alltools-linux-arm7-1.6.7-ab5646c5.tar.gz
tar -zxvf geth-...
cd geth..
sudo cp geth /usr/local/bin
screen
geth --fast --rinkeby --networkid 4 --rpc
CTRL+A then "d" to detach and screen -r <pid> to recover


### Install nodejs npm and truffle
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt install nodejs
$ sudo npm install -g truffle

### Deploy and build an Dapp
mkdir Proj
cd Proj
truffle init

### truffle.js
module.exports = {
  rpc: {
    host: 'localhost',
    port: '8545'
  },
  networks: {
    development: {
      host: 'localhost',
      port: 8545,
      network_id: '*' // Match any network id
    },
   host: "localhost", // Connect to geth on the specified
      port: 8545,
      from: "0xAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", // default address to use for any transaction Truffle makes during migrations
      network_id: 4,
      gas: 4612388 // Gas limit used for deploys
  }
}

### run geth

geth --fast --rinkeby --rpc --rpcapi db,eth,net,web3,personal --unlock="0xAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"