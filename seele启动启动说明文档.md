# seele启动
## 启动node节点
		
#### 前期准备：
<p>
	&emsp;&emsp;安装go1.7或以上版本，安装C编译器。
</p>
<p>
	&emsp;&emsp;进入seeleteam\go-seele\cmd\node下，运行：go build；若是首次运行会出现一个node可执行文件。
</p>

#### 运行node节点：

##### &emsp;&emsp;windows平台下：
<p>
	&emsp;&emsp;&emsp;&emsp;<b>单节点运行</b>：
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;cmd窗口运行： node start -c 配置文件路径
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;默认是会启动miner,不启动metrics，当然也可以在上述命令后面，加上-m "stop"配置不启动miner,加上-t true配置启动metrics。
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;<b>多节点运行</b>：
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;cmd窗口1运行： node start -c ./config/node1.json；
</p>
<p>
        &emsp;&emsp;&emsp;&emsp;cmd窗口2运行： node start -c ./config/node2.json
</p>

##### &emsp;&emsp;linux&mac平台下：
<p>
	&emsp;&emsp;&emsp;&emsp;<b>单节点运行</b>：
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;命令窗口运行： ./node start -c 配置文件路径
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;默认是会启动miner,不启动metrics，当然也可以在上述命令后面，加上-m "stop"配置不启动miner，加上-t true配置启动metrics。
</p>
<p>
	&emsp;&emsp;注：在seeleteam\go-seele\cmd\node路径下的config文件中，有四个相应的模板配置文件，可以选择其中一个来做node启动案例。
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;<b>多节点运行</b>：
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;命令窗口1运行： ./node start -c ./config/node1.json；
</p>
<p>
        &emsp;&emsp;&emsp;&emsp;命令窗口2运行： ./node start -c ./config/node2.json
</p>

#### 自定义配置：
<p>
	&emsp;&emsp;当然，你也可以选择自定义配置，不用默认模板配置来启动；自定义配置如下：
</p>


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
	  "metrics": {
	    "Addr": "127.0.0.1:8086",
	    "Duration": 10,
	    "Database": "influxdb",
	    "Username": "test",
	    "Password": "test123"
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

<table> <tbody>
<tr>
<th>域</th>
<th>参数</th>
<th>解释</th>
</tr>
<tr>
<th rowspan="5">basic</th>
<td>name</td>
<td>节点名称</td>
</tr>
<tr>
<td>version</td>
<td>节点版本</td>
</tr>
<tr>
<td>dataDir</td>
<td>节点的文件系统路径，用于存储数据</td>
</tr>
<tr>
<td>address</td>
<td>address是启动RPC服务器的地址</td>
</tr>
<tr>
<td>coinbase</td>
<td>挖矿使用的coinbase</td>
</tr>


<tr>
<th rowspan="4">p2p</th>
<td>privateKey</td>
<td>p2p模块的私钥，不要作为任何帐户使用</td>
</tr>
<tr>
<td>staticNodes</td>
<td>静态节点，当节点开始时，它将被连接以查找更多的节点</td>
</tr>
<tr>
<td>address</td>
<td>p2p服务器将侦听传入的tcp连接，它是用于Kad协议的udp地址</td>
</tr>
<tr>
<td>networkID</td>
<td>networkID用于定义网络类型，例如主网络和测试网</td>
</tr>


<tr>
<th rowspan="2">log</th>
<td>isDebug</td>
<td>如果IsDebug是正确的，日志级别将是debug级别，否则将是InfoLevel</td>
</tr>
<tr>
<td>printLog</td>
<td>如果PrintLog为真，那么所有的日志将被打印在控制台中，否则它们将被存储在文件中</td>
</tr>


<tr>
<th rowspan="3">httpServer</th>
<td>address</td>
<td>address是HTTP rpc服务的地址。</td>
</tr>
<tr>
<td>crosssorgins</td>
<td>crosssorgins是发送到请求客户端的跨源资源共享头。请注意，CORS是一种浏览器强制安全性，它对自定义HTTP客户端完全无用</td>
</tr>
<tr>
<td>whiteHost</td>
<td>whiteHost是传入请求中允许的主机名的白列表。</td>
</tr>


<tr>
<th rowspan="2">wsserver</th>
<td>address</td>
<td>address是Websocket rpc服务的地址</td>
</tr>
<tr>
<td>pattern</td>
<td>请求路径匹配符号</td>
</tr>

<tr>
<th rowspan="5">metrics</th>
<td>Addr</td>
<td>metrics模块IP地址和端口号</td>
</tr>
<tr>
<td>Duration</td>
<td>时长</td>
</tr>    
<tr>
<td>Database</td>
<td>数据库名称</td>
</tr>       
<tr>
<td>Username</td>
<td>名称</td>
</tr>   
<tr>
<td>Password</td>
<td>密码</td>
</tr>  


<tr>
<th rowspan="3">genesis</th>
<td>accounts</td>
<td>帐户，帐户信息的起源块用于测试</td>
</tr>
<tr>
<td>difficult</td>
<td>难度值；开采初期困难，尽量用更大的难度，因为区块选择总难</td>
</tr>
<tr>
<td>shard</td>
<td>shard是创世纪块的分片数</td>
</tr>
</table>


#### 帮助：


			运行：node -h

			use "node help [<command>]" for detailed usage

			Usage:
			  node [command]

			Available Commands:
			  help        Help about any command
			  key         generate a key pair with specified shard number
			  start       start the node of seele
			  validatekey validate the private key and generate its public key

			Flags:
			  -a, --addr string   rpc address (default "127.0.0.1:55027")
			  -h, --help          help for node

			Use "node [command] --help" for more information about a command.

#### 其它：
<p>
	&emsp;&emsp;生成公私钥，命令窗口运行： node key
</p>
<p>
	&emsp;&emsp;根据私钥生成公钥，命令窗口运行： node validatekey 私钥
</p>


## 启动client节点
		
#### 前期准备：
<p>
	&emsp;&emsp;安装go1.7或以上版本，安装C编译器。
</p>
<p>
	&emsp;&emsp;进入seeleteam\go-seele\cmd\client下, 运行：go build；若是首次运行会出现一个client可执行文件。
</p>
<p>
#### 运行client节点：
<p>
	&emsp;&emsp;windows平台下：
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;cmd窗口运行： client  
</p>
<p>
	&emsp;&emsp;linux&mac平台下：
</p>
<p>
	&emsp;&emsp;&emsp;&emsp;命令窗口运行： ./client  
</p>
<p>

#### 帮助：
			运行：client -h

			rpc client to interact with node process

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