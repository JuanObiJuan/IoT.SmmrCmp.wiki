# Flash Raspbian Jessie Lite in to a SD Card

* From windows
1. Download and Install [Etcher](https://etcher.io/).
2. Download Raspbian Jessie Lite from [here](https://downloads.raspberrypi.org/raspbian_lite_latest)
3. Connect an SD card reader with the SD card inside.
4. Open Etcher and select from your hard drive the Raspberry Pi .img or  .zip file you wish to write to the SD card.
5. Select the SD card you wish to write your image to.
6. Review your selections and click 'Flash!' to begin writing data to the SD card.

* From linux
1. Download the image, open a console and write

    `
    $ wget https://downloads.raspberrypi.org/raspbian_lite_latest
    `

2. Flash the image to the sd card

# Change some files inside the card before start

1. To enable ssh access put inside the root sdcard an empty file with filename ssh

2. To connect the raspberry pi to the wireless network put inside an UNIX file called **wpa_supplicant.conf** with the wireless network info to connect:

`    network={`
        `ssid="TheWIFISSIDNAME"`
        `psk="thepassword"`
        `key_mgmt=WPA-PSK`
     `}`

# Connect to the pi
1. Insert the card
2. Power the board
3. Wait a bit an ssh to the board
`ssh pi@192.168.X.X`
4. Check you are in a raspberry 3 board
`pi$ uname -m`
`arm7l`

### Update apt-get and install some tools

sudo apt-get update
sudo apt-get install ssh git vim screen

### Activate ssh service
sudo systemctl enable ssh
sudo systemctl start ssh

### Install Geth

`wget https://gethstore.blob.core.windows.net/builds/geth-alltools-linux-arm7-1.6.7-ab5646c5.tar.gz`
`tar -zxvf geth-...`
`cd geth..`
`sudo cp geth /usr/local/bin`

### Run Geth in Rinkeby test nertwork
`screen`
`geth --networkid=4 --fast --rinkeby --rpc --rpcapi db,eth,net,web3,personal`

* CTRL+A then "d" to detach and leave the process running in the background
* To recover the terminal:
`  screen -r <pid> to recover`

### Create an account in Rinkeby test nertwork
1. You have to have first geth running in Rinkeby network
2. Go to geth rinkeby folder and run geth with attach file
`cd .ethereum/rinkeby`
`geth attach geth.ipc`
`Welcome to the Geth JavaScript console!`
`instance: Geth/v1.6.7-stable-ab5646c5/linux-arm/go1.8.3`
`modules: admin:1.0 clique:1.0 debug:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0`

3. Check accounts
`> eth.accounts`
`[]`
4. Create an account
`personal.newAccount("somepasswordhere")`
`"0xa47e8dad30b9f876e03578a78cab588acd8f92ff`"
`eth.coinbase`
`0xa47e8dad30b9f876e03578a78cab588acd8f92ff`
5. Check the balance
`eth.getBalance(eth.coinbase)`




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

### Truffle project. Create a contract
mkdir myProject
cd myProject
npm install web3
vim SmartToken.js
===
pragma solidity ^0.4.0;

contract SmartToken {
    mapping(address => uint) tokens;

    event OnValueChanged(address indexed _from, uint _value);

    function depositToken(address recipient, uint value) returns (bool success) {
        tokens[recipient] += value;

        OnValueChanged(recipient, tokens[recipient]);
        return true;
    }

    function withdrawToken(address recipient, uint value) returns (bool success) {
        if ((tokens[recipient] - value) < 0) {
            tokens[recipient] = 0;
        } else {
            tokens[recipient] -= value;
        }

        OnValueChanged(recipient, tokens[recipient]);
        return true;
    }

    function getTokens(address recipient) constant returns (uint value) {
        return tokens[recipient];
    }
}

===