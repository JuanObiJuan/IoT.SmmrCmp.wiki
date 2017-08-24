# To run the listener App
* You need to have already installed node, geth with an valid account and screen ([here](https://github.com/JuanObiJuan/IoT.SmmrCmp/wiki/Raspberry-Pi-3))
* Then create a node default project and install web3 and node-grovepi
```
mkdir contractListener
cd contractListener
node init
npm install web3@0.20 npm install onoff node-grovepi
```
* Start geth with your account unblocked
```
$ screen
$ geth --networkid=4 --fast --rinkeby --rpc --rpcapi db,eth,net,web3,personal --unlock="0xa47e8dad30b9f876e03578a78cab588acd8f92ff"
[...]
Unlocking acount...
Passphrase:<yourpasswordhere>
```
* Then CTRL+A and then D to detach the process from the console
* Then edit the file
```
$ vim contractListener.js
```
* And put there this code
```
var i2c = require('./node_modules/i2c-bus/i2c-bus');
var sleep = require('./node_modules/sleep/');
var GrovePi = require('node-grovepi').GrovePi

var Board = GrovePi.board

var DISPLAY_RGB_ADDR = 0x62;
var DISPLAY_TEXT_ADDR = 0x3e;

function setRGB(i2c1, r, g, b) {
  i2c1.writeByteSync(DISPLAY_RGB_ADDR,0,0)
  i2c1.writeByteSync(DISPLAY_RGB_ADDR,1,0)
  i2c1.writeByteSync(DISPLAY_RGB_ADDR,0x08,0xaa)
  i2c1.writeByteSync(DISPLAY_RGB_ADDR,4,r)
  i2c1.writeByteSync(DISPLAY_RGB_ADDR,3,g)
  i2c1.writeByteSync(DISPLAY_RGB_ADDR,2,b)
}

function textCommand(i2c1, cmd) {
  i2c1.writeByteSync(DISPLAY_TEXT_ADDR, 0x80, cmd);
}

function setText(i2c1, text) {
  textCommand(i2c1, 0x01) // clear display
  sleep.usleep(50000);
  textCommand(i2c1, 0x08 | 0x04) // display on, no cursor
  textCommand(i2c1, 0x28) // 2 lines
  sleep.usleep(50000);
  var count = 0;
  var row = 0;
  for(var i = 0, len = text.length; i < len; i++) {
    if(text[i] === '\n' || count === 16) {
      count = 0;
      row ++;
        if(row === 2)
          break;
      textCommand(i2c1, 0xc0)
      if(text[i] === '\n')
        continue;
    }
    count++;
    i2c1.writeByteSync(DISPLAY_TEXT_ADDR, 0x40, text[i].charCodeAt(0));
  }
}

var lcdText = "Reading \n contract...";
var r = 100;
var g = 100;
var b = 100;

var board = new Board({
    debug: true,
    onError: function(err) {
      console.log('Something wrong just happened')
      console.log(err)
    },
    onInit: function(res) {
      if (res) {
        console.log('GrovePi Version :: ' + board.version())

        var i2c1 = i2c.openSync(1);
        setText(i2c1, lcdText);
        setRGB(i2c1, r, g, b);
        i2c1.closeSync();
      }
    }

  })
board.init();

//_____________________________________________________


// Interaction with Ethereum
var Web3 = require('web3')
var web3 = new Web3()

// connect to the local node
web3.setProvider(new web3.providers.HttpProvider('http://localhost:8545'))

// The contract that we are going to interact with
var contractAddress = '0xA62Dcc288E04A2C7c25d10f86C9E1C709f516294'

// Define the ABI (Application Binary Interface)
var ABI = JSON.parse('[ { "constant": false, "inputs": [ { "name": "recipient", "type": "address" }, { "name": "value", "type": "uint256" } ], "name": "depositToken", "outputs": [ { "name": "success", "type": "bool" } ], "payable": false, "type": "function" }, { "constant": true, "inputs": [ { "name": "recipient", "type": "address" } ], "name": "getTokens", "outputs": [ { "name": "value", "type": "uint256", "value": "0" } ], "payable": false, "type": "function" }, { "constant": false, "inputs": [ { "name": "recipient", "type": "address" }, { "name": "value", "type": "uint256" } ], "name": "withdrawToken", "outputs": [ { "name": "success", "type": "bool" } ], "payable": false, "type": "function" }, { "constant": false, "inputs": [ { "name": "recipient", "type": "address" } ], "name": "ResetTokens", "outputs": [], "payable": false, "type": "function" }, { "anonymous": false, "inputs": [ { "indexed": true, "name": "_from", "type": "address" }, { "indexed": false, "name": "_value", "type": "uint256" } ], "name": "OnValueChanged", "type": "event" } ]')

// contract object
var contract = web3.eth.contract(ABI).at(contractAddress)

// display initial state
showStatus()

var onValueChanged = contract.OnValueChanged({_from: web3.eth.coinbase});

onValueChanged.watch(function(error, result) {
 if (!error) {
 showStatus()
 }
})


// power the LED according the value of the token
function showStatus() {
 console.log('showing status')
 // retrieve the value of the token
 var token = contract.getTokens(web3.eth.coinbase)
 console.log('token = '+token)
 // display the LED according the value of the token
lcdText = 'Tokens: \n'+token;
 if (token >= 1) {
 // Green: you have enough token
 r = 33;
 g = 255;
 b = 33;
 } else {
 //you dont have tokens
 r = 255;
 g = 33;
 b = 33;
 }
 var i2c1 = i2c.openSync(1);
 setText(i2c1, lcdText);
 setRGB(i2c1, r, g, b);
 i2c1.closeSync();

}
```

* Run the app
```
$ node contractListener.js
```

