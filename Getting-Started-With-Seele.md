## Setting Up a Node

- Preparations: 
  - Install [Go v1.10](https://golang.org/doc/install) or higher, [Git](https://git-scm.com/downloads), and the [C compiler](#gcc-install-newbie-guide). 
  - Clone the go-seele repository to the [GOPATH](https://github.com/golang/go/wiki/SettingGOPATH) directory :
`
go get -u -v github.com/seeleteam/go-seele/...
`
  - In seeleteam\go-seele\cmd\node, run: `go build`; if you are running this for the first time a node executable object will appear. 
- Running a Node: 

> If you run into the error related to "genesis block hash mismatch", follow the solution located [here](#genesis-block-hash-mismatch).

  - On Windows:
    - Running a Singular Node：
      - In the cmd window, run: `node start -c` [.\config\node1.json](#node1)
      - By default this will start the miner, not metrics. You can add flags -m "stop" to not start the miner, or -t true to [start metrics](#start-metrics).
    - Running Multiple Nodes：
      - In one cmd window, run: `node start -c .\config\node1.json`
      - In a second cmd window, run: `node start -c .\config\node2.json`

  - On Linux & Mac:
    - Running a Singular Node：
      - On terminal, run: `./node start -c ./config/node1.json`
      - By default this will start the miner, not metrics. You can add flags -m "stop" to not start the miner, or -t true to [start metrics](#start-metrics).


     Note: in the config file under the seeleteam\go-seele\cmd\node path, there are 4 different module configurations that you can choose from to start your node. 

    - Running Multiple Nodes：
      - In one terminal window, run: `./node start -c ./config/node1.json`
      - In another terminal window, run: `./node start -c ./config/node2.json`

- Custom Configurations:
  
   You can choose your own custom module configurations and not use the default module configurations to start your node. The custom configurations are below:
   (`Notes: you can follow` [Join Seele Network](https://github.com/seeleteam/go-seele/wiki/Join-Seele-Network) `to join Seele Network`)
<a name="node1">

	{
	  "basic":{
	    "name": "seele node1",
	    "version": "1.0",
	    "dataDir": "node1",
	    "address": "0.0.0.0:55027",
	    "coinbase": "0x010117ee8edfd14a1925e45e4cb698f195651b5a136e69ee9b394b7e8166cb1f"
	  },
	  "p2p": {
	    "privateKey": "0x8c5fe84f836732ae7935e70ed7f578851fabf533d327a36b4e9fc49b455aa721",
	    "staticNodes": [],
	    "address": "0.0.0.0:39007",
	    "networkID": 1
	  },
	  "log": {
	    "isDebug": true,
	    "printLog": false
	  },
	  "httpServer": {
	    "address": "127.0.0.1:65027",
	    "crosssorgins": [
	      "*"
	    ],
	    "whiteHost": [
	      "*"
	    ]
	  },
	  "wsserver": {
	    "address": "127.0.0.1:8080",
	    "pattern": "/ws"
	  },
	  "genesis": {
	    "accounts":{
	      "0x010171048615cfef6d03e10df133200a4266d3a8856795dd7e8873e300ecfbe4":100,
	      "0x01014a36b60fbd2bf80b1f9da08d98b11166075a595622fedca4435ec35533e0":200
	    },
	    "difficult":10000000,
	    "shard":1
	  }
	}

</a>

<table> <tbody>
<tr>
<th>Domain</th>
<th>Parameter</th>
<th>Explanation</th>
</tr>
<tr>
<th rowspan="5">basic</th>
<td>name</td>
<td>Name of node</td>
</tr>
<tr>
<td>version</td>
<td>Version of node</td>
</tr>
<tr>
<td>dataDir</td>
<td>System file path of node, used to store data</td>
</tr>
<tr>
<td>address</td>
<td>Address to start RPC server</td>
</tr>
<tr>
<td>coinbase</td>
<td>Coinbase used to mine</td>
</tr>


<tr>
<th rowspan="4">p2p</th>
<td>privateKey</td>
<td>Private key for the p2p module, not used as an account</td>
</tr>
<tr>
<td>staticNodes</td>
<td>A static node. When the node is started, it will be connected to search for more nodes.</td>
</tr>
<tr>
<td>address</td>
<td>The p2p server will listen on the TCP connection, which is used as the UDP address for the Kad protocol.</td>
</tr>
<tr>
<td>networkID</td>
<td>Used to indicate the network type. For example, 1 is testnet, 2 is mainnet.</td>
</tr>


<tr>
<th rowspan="2">log</th>
<td>isDebug</td>
<td>If IsDebug is true, the log will be on the debug level, otherwise it will be on the info level.</td>
</tr>
<tr>
<td>printLog</td>
<td>If PrintLog is true, then all logs will be printed on the console, otherwise it will be written and stored in a file.</td>
</tr>


<tr>
<th rowspan="3">httpServer</th>
<td>address</td>
<td>HTTP RPC's service address.</td>
</tr>
<tr>
<td>crosssorgins</td>
<td>Sent to the client's cross-origin resource sharing origin. Note that CORS is a type of forced safety measure by the browser, which is irrelevant to the client's custom HTTP.</td>
</tr>
<tr>
<td>whiteHost</td>
<td>Whitelist of permitted hosts.</td>
</tr>


<tr>
<th rowspan="2">wsserver</th>
<td>address</td>
<td>Address of Websocket RPC server.</td>
</tr>
<tr>
<td>pattern</td>
<td>Pattern to request path.</td>
</tr>

<tr>
<th rowspan="3">genesis</th>
<td>accounts</td>
<td>Account information of the genesis block, used for testing.</td>
</tr>
<tr>
<td>difficult</td>
<td>Difficulty level: should be difficult near the beginning in order for easier block creation.</td>
</tr>
<tr>
<td>shard</td>
<td>Number of shards in the genesis block.</td>
</tr>
</table>


- Help:
<a name="help1">

	To run：node -h

	use "node help [<command>]" for detailed usage

	Usage:
	  node [command]

	Available Commands:
	  help        Help about any command
	  key         generate a key pair with specified shard number
	  start       start the node of Seele
	  validatekey validate the private key and generate its public key

	Flags:
	  -a, --addr string   rpc address (default "127.0.0.1:55027")
	  -h, --help          help for node

	Use "node [command] --help" for more information about a command.
</a>

- Others:
  - To create a public and private key, run in the command window: node key
  - To create a public key based on the private key,run in the command window: node validatekey -k PRIVATEKEY

## Create a Client Node:
		
- Preparations:
  - Install go v1.7 or higher and the C compiler. 
  - In seeleteam\go-seele\cmd\client, run: `go build`. If you are running this for the first time, a client executable object will appear.

- Running a Client Node:
  - On Windows:
    - In the command window, run: `client`
  - On Mac & Linux:
    - In the command window, run: `./client`  

- Help:
<a name="help">

	To run：client -h

	rpc client to interact with node processes

	Usage:
	  client [command]

	Available Commands:
	  getbalance              get the balance of an account
	  getblockbyhash          get block info by block hash
	  getblockbyheight        get block info by block height
	  getblockheight          get block height of the chain head
	  getblockrlp             get block rlp hex by block height
	  getblocktxcountbyhash   get block transaction count by hash
	  getblocktxcountbyheight get block transaction count by height
	  getinfo                 get the miner info
	  getnetworkversion       get current network version
	  getpeercount            get count of connected peers
	  getpeersinfo            get seele peers info
	  getprotocolversion      get seele protocol version
	  gettransactionbyhash    get transaction count by hash
	  gettxbyhashandindex     get transaction by hash and index
	  gettxbyheightandindex   get transaction by block height and index
	  gettxpoolcontent        get content of the tx pool
	  gettxpooltxcount        get the number of all processable transactions contained within the transaction pool
	  help                    Help about any command
	  key                     generate a key pair with specified shard number
	  miner                   miner actions
	  printblock              get block pretty printed form by block height
	  savekey                 save the key
	  sendtx                  send a tx to the miner

	Flags:
	  -a, --addr string     rpc address (default "127.0.0.1:55027")
	  -h, --help            help for client
	  -w, --wsaddr string   websocket rpc address (default "ws://127.0.0.1:8080/ws")

	Use "client [command] --help" for more information about a command.
</a>

## Three common scene commands:

- Prepare:
  - The commands mentioned next, if you don't know how to use it, please check the [wiki](https://github.com/seeleteam/go-seele/wiki/API-Document) in detail.
  - A, B two accounts, for convenience, A is From address, B is To addres, both A and B are on shard 1.

    generate A account:
  ```
  // Request
  node key --shard 1

  // Response
  public key:  0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1
  private key: 0x28f74ba46964f6bd09be55654d58eacea72b57449d5636a8c347c15a9104fbc3
  ```

    generate B account:
  ```
  // Request
  node key --shard 1

  // Response
  public key:  0x8265c349202766606d222882dbcaf6d8292d7761
  private key: 0xca0f172479226027cef3e763423d398da7a9b2df0bae944e8c26ae5e4a63f6cc
  ```

    Sometimes you may need to generate the from address keyfile, command:
  ```
  // Request
  client savekey --privatekey 0x28f74ba46964f6bd09be55654d58eacea72b57449d5636a8c347c15a9104fbc3 --file .keystore-shard1

  // Response
  Password:
  Repeat password:
  store key successful
  ```

### 1. Tranfer
  - Of course, you need a rich account to transfer money (for example, 10 fans) to A.    
    > Use the following example need to add the `--accounts` parameter when you need to start the node, command:
    > `node start -c ./config/node1.json --accounts ./config/accounts.json`
  ```
  // Request
  client sendtx --amount 10 --fee 1 --from ./keyfile/shard1-0x0a57a2714e193b7ac50475ce625f2dcfb483d741 --to 0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1

  // Response
  Please input your key file password:
  account 0x0a57a2714e193b7ac50475ce625f2dcfb483d741 current nonce: 3, sending nonce: 3
  transaction sent successfully
  {
        "Hash": "0x548d7cf43e099b90293b8cc973f39fb2a627f32fe8d6337bcd2fb43125ea7ba2",
        "Data": {
                "From": "0x0a57a2714e193b7ac50475ce625f2dcfb483d741",
                "To": "0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1",
                "Amount": 10,
                "AccountNonce": 3,
                "Fee": 1,
                "Timestamp": 0,
                "Payload": ""
        },
        "Signature": {
                "Sig": "EmaBZqm/4sH+VzAfjpB8EpyhMesFyqU0qtr6MfcPyfsHK1Yk7SCisurT+feSxTk6uVzC26rylklLR12vwXrTuwA="
        }
  }
  ```

  - Query the transfer result with the tx `Hash`.
  ```json
  // Request
  client getreceipt --hash 0x548d7cf43e099b90293b8cc973f39fb2a627f32fe8d6337bcd2fb43125ea7ba2

  // Resposne
{
        "contract": "0x",
        "failed": false,
        "poststate": "0x3ff9308feb7d9b568bda9d862c16ac25f46a2fbe2490fe3b23988c94788afd0f",
        "result": "0x",
        "totalFee": 1,
        "txhash": "0x24e669798fe287683526c1fe431a3706a85a9f2230dfeac449de340d603712bc",
        "usedGas": 0
}
  ```
The result of `"failure": false`row, indicating that the transfer was successful.
By the way, if tx is not packed by the miner or the miner is packing, you may see`get error when call rpc leveldb: not found`. Don't worry, just wait for servals seconds, or you can use `client gettxbyhash` to query tx `status`.

  - Confirm the A balance.
  ```
  // Request
  client getbalance --account 0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1

  // Response
  {
        "Account": "0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1",
        "Balance": 10
  }
  ```

### 2. Deploy contract
  - For the sake of convenience, use A deploy the `simple_storage.sol` contract.
  ```golang
  // Request
client.exe sendtx --amount 0 --fee 123 --from .keystore-shard1 --payload 0x6080604052601760005534801561001557600080fd5b506102c7806100256000396000f30060806040526004361061004c576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b1146100515780636d4ce63c1461007e575b600080fd5b34801561005d57600080fd5b5061007c600480360381019080803590602001909291905050506100a9565b005b34801561008a57600080fd5b50610093610183565b6040518082815260200191505060405180910390f35b7f523b2fb716b59c8e374bb3ea0f14ce672f9ac295b25470c403ad377306abb10260405180806020018281038252600b8152602001807f736574206765744c6f673100000000000000000000000000000000000000000081525060200191505060405180910390a17fe84bb31d4e9adbff26e80edeecb6cf8f3a95d1ba519cf60a08a6e6f8d62d810060405180806020018281038252600b8152602001807f736574206765744c6f673200000000000000000000000000000000000000000081525060200191505060405180910390a18060008190555050565b60007f978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc433604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001806020018281038252600a8152602001807f676574206765744c6f67000000000000000000000000000000000000000000008152506020019250505060405180910390a17f523b2fb716b59c8e374bb3ea0f14ce672f9ac295b25470c403ad377306abb10260405180806020018281038252600b8152602001807f676574206765744c6f673100000000000000000000000000000000000000000081525060200191505060405180910390a161029360106100a9565b6000549050905600a165627a7a72305820f0c2329708a3b95a24b787f96c52da84d772a95a6198e8446c48d951689c282f0029

  // Response
Please input your key file password:
account 0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1 current nonce: 0, sending nonce: 0
transaction sent successfully
{
        "Hash": "0x2dc7c0875d3bd8dbb5cedc4332af1d759f07ed59b1190c62d70ffbe85a055750",
        "Data": {
                "From": "0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1",
                "To": "0x0000000000000000000000000000000000000000",
                "Amount": 0,
                "AccountNonce": 0,
                "Fee": 123,
                "Timestamp": 0,
                "Payload": "0x6080604052601760005534801561001557600080fd5b506102c7806100256000396000f30060806040526004361061004c576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b1146100515780636d4ce63c1461007e575b600080fd5b34801561005d57600080fd5b5061007c600480360381019080803590602001909291905050506100a9565b005b34801561008a57600080fd5b50610093610183565b6040518082815260200191505060405180910390f35b7f523b2fb716b59c8e374bb3ea0f14ce672f9ac295b25470c403ad377306abb10260405180806020018281038252600b8152602001807f736574206765744c6f673100000000000000000000000000000000000000000081525060200191505060405180910390a17fe84bb31d4e9adbff26e80edeecb6cf8f3a95d1ba519cf60a08a6e6f8d62d810060405180806020018281038252600b8152602001807f736574206765744c6f673200000000000000000000000000000000000000000081525060200191505060405180910390a18060008190555050565b60007f978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc433604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001806020018281038252600a8152602001807f676574206765744c6f67000000000000000000000000000000000000000000008152506020019250505060405180910390a17f523b2fb716b59c8e374bb3ea0f14ce672f9ac295b25470c403ad377306abb10260405180806020018281038252600b8152602001807f676574206765744c6f673100000000000000000000000000000000000000000081525060200191505060405180910390a161029360106100a9565b6000549050905600a165627a7a72305820f0c2329708a3b95a24b787f96c52da84d772a95a6198e8446c48d951689c282f0029"
        },
        "Signature": {
                "Sig": "NLD095dp1mGE8nUCFQRZs+4Hchtj4oDrl2pN2cqfNH1h+ruKtuBbrR+RoWkZ7XNqjaoA9qlIYC4zDRP6XJK4ZAE="
        }
}
  ```
If you display `get error when call rpc balance is not enough, account:0xb4153ca4090a11af1984cdf20b0d0cbed5ff97a1, balance:10, amount:0, fee:123`, that's right, I deliberately, quickly fill the money. 

  - Query the contract address
  ```golang
// Request
client getreceipt --hash 0x2dc7c0875d3bd8dbb5cedc4332af1d759f07ed59b1190c62d70ffbe85a055750

// Response
{        
        "contract": "0xc3e7b32db87dd5b8d70a78666518c6395d0f0092",        
        "failed": false,        
        "poststate": "0x95aba1a84082de5b83f3f2bac4c5d71f21725d1228435b0af7a55ca807056a9b",        
        "result": "0x60806040526004361061004c576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b1146100515780636d4ce63c1461007e575b600080fd5b34801561005d57600080fd5b5061007c600480360381019080803590602001909291905050506100a9565b005b34801561008a57600080fd5b50610093610183565b6040518082815260200191505060405180910390f35b7f523b2fb716b59c8e374bb3ea0f14ce672f9ac295b25470c403ad377306abb10260405180806020018281038252600b8152602001807f736574206765744c6f673100000000000000000000000000000000000000000081525060200191505060405180910390a17fe84bb31d4e9adbff26e80edeecb6cf8f3a95d1ba519cf60a08a6e6f8d62d810060405180806020018281038252600b8152602001807f736574206765744c6f673200000000000000000000000000000000000000000081525060200191505060405180910390a18060008190555050565b60007f978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc433604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001806020018281038252600a8152602001807f676574206765744c6f67000000000000000000000000000000000000000000008152506020019250505060405180910390a17f523b2fb716b59c8e374bb3ea0f14ce672f9ac295b25470c403ad377306abb10260405180806020018281038252600b8152602001807f676574206765744c6f673100000000000000000000000000000000000000000081525060200191505060405180910390a161029360106100a9565b6000549050905600a165627a7a72305820f0c2329708a3b95a24b787f96c52da84d772a95a6198e8446c48d951689c282f0029",
        "totalFee": 100123,
        "txhash": "0x2dc7c0875d3bd8dbb5cedc4332af1d759f07ed59b1190c62d70ffbe85a055750",
        "usedGas": 162396
}
  ```
The result of `"failure": false`row, which indicates the deploy contract was successful.
The result of `"contract": "0xc3e7b32db87dd5b8d70a78666518c6395d0f0092"` row is the contract address.

### 3. Call contract


## [GCC](https://gcc.gnu.org/) install newbie guide

Install Document: https://gcc.gnu.org/install/

Download Link: https://gcc.gnu.org/install/binaries.html

Or you can go directly to the [website](https://sourceforge.net/projects/mingw-w64/files/mingw-w64/mingw-w64-release/) to download the release installer. (Recommend)

## Start Metrics

If you want to start the metrics, it is necessary to install InfluxDB first.

Download Link: https://portal.influxdata.com/downloads

After downloading Influxdb, go to the Influxdb folder and update Influxdb.conf:
```
[http]
  # Determines whether the HTTP endpoint is enabled.
  # enabled = true

  # The bind address used by the HTTP service.
  # bind-address = ":8086"
  bind-address = ":8087"
```

Then, start the influxdb with influxdb.conf.
```
influxd run -config influxdb.conf
```

And in another cmd window, use the influxdb client to create the database "influxdb".
```
influx -port 8087
create database influxdb
exit
```

Finally, start the node with -t true.

## Q&A
### genesis block hash mismatch

If the log looks like the following:
- Windows:
```
data folder: C:\Users\seele\.seele\node1
INFO[0000] NewSeeleService BlockChain datadir is C:\Users\seele\.seele\node1\db\blockchain  caller="seeleservice.go:62" module=seele
INFO[0000] NewSeeleService account state datadir is C:\Users\seele\.seele\node1\db\accountState  caller="seeleservice.go:72" module=seele
ERRO[0000] NewSeeleService genesis.Initialize err. genesis block hash mismatch  caller="seeleservice.go:88" module=seele
genesis block hash mismatch
```
- Linux:
```
log folder: /var/folders/dq/mcz24sr571g48wrbjvdbpndw0000gn/T/seeleTemp/log
data folder: /Home/seele/.seele/node1
INFO[0000] NewSeeleService BlockChain datadir is /Home/seele/.seele/node1/db/blockchain  caller="seeleservice.go:62" module=seele
INFO[0000] NewSeeleService account state datadir is /Home/seele/.seele/node1/db/accountState  caller="seeleservice.go:72" module=seele
ERRO[0000] NewSeeleService genesis.Initialize err. genesis block hash mismatch  caller="seeleservice.go:88" module=seele
genesis block hash mismatch
```
You can just delete the .seele/node1 folder and restart. The absolute path to the .seele folder is in the logs printed above. 
