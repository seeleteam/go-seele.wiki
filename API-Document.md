# JSON RPC API
JSON is a lightweight data exchange format. It can represent numbers, strings, ordered value sequences and key-value pairs.

JSON-RPC is a stateless, lightweight Remote Procedure Call(RPC) protocol. It defines several data structures and relevant rules to handle them. JSON-RON is transmission-agnostic, because it can be used in situations like process, socket, HTTP or different message transmission environment. It uses JSON(RFC 4627) as data format.

## JSON-RPC Support
| Type | Support or Not |
|-------|:------------:|
| JSON-RPC 1.0 | &#x2713; |
| JSON-RPC 2.0 | &#x2713; |
| Batch Requests | &#x2713; |
| HTTP | &#x2713; |
| WS | &#x2713; |

## JSON-RPC Port
Default port:

| Client | Type | Address |
|-------|-------|:------------|
| Go | jsonrpc-2.0 |http://localhost:55027 |
| Go | http |http://localhost:65027 |
| Go | websocket |http://localhost:8080 |

## JSON-RPC Example
Currently three measures are supported to access: directly call methods in go, client access and HTTP access.
- GO methods call
```bash
seele.GetInfo(input interface{}, info *MinerInfo) error
```
- Client call
```bash
client.exe getinfo -a 127.0.0.1:55027
```
- RPC call
```bash
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetInfo","params":[],"id":1}' localhost:55027
```

## JSON-RPC List
At present, there are several RPCs with different namespaces：
- `seele`:node data manipulation and procurement / acquisition
- `txpool`:transaction pool management
- `download`:block synchronization processing
- `network`:connection management
- `miner`:miner manipulation
- `debug`:node debugging

| [seele](#seele) | [txpool](#txpool) | [download](#download) | [network](#network) | [miner](#miner) | [debug](#debug) |
|:-------|:-------|:-------|:-------|:-------|:-------|
| [GetInfo](#GetInfo) | [GetBlockTransactionCountByHeight](#GetBlockTransactionCountByHeight) | [GetStatus](#GetStatus) | [GetPeersInfo](#GetPeersInfo) | [Start](#Start) | [GetBlockRlp](#GetBlockRlp) |
| [GetBalance](#GetBalance) | [GetBlockTransactionCountByHash](#GetBlockTransactionCountByHash) |  | [GetPeerCount](#GetPeerCount) | [Stop](#Stop) | [PrintBlock](#PrintBlock) |
| [AddTx](#AddTx) | [GetTransactionByBlockHeightAndIndex](#GetTransactionByBlockHeightAndIndex) |  | [GetNetworkVersion](#GetNetworkVersion) | [Hashrate](#Hashrate) | [GetTxPoolContent](#GetTxPoolContent) |
| [GetAccountNonce](#GetAccountNonce) | [GetTransactionByBlockHashAndIndex](#GetTransactionByBlockHashAndIndex) |  | [GetProtocolVersion](#GetProtocolVersion) |  | [GetTxPoolTxCount](#GetTxPoolTxCount) |
| [GetBlockHeight](#GetBlockHeight) | [GetTransactionByHash](#GetTransactionByHash) |  |  |  |  |
| [GetBlockByHeight](#GetBlockByHeight) |  |  |  |  |  |
| [GetBlockByHash](#GetBlockByHash) |  |  |  |  |  |

### seele
RPC collection provided for public for blockchain node and transaction manipulation 

***

#### GetInfo
The method returns information such as basic account address and current block height of the miner.

| Type | Template|
|-------|-------|
| Go | `seele.GetInfo(input interface{}, info *MinerInfo) error` |
| Console | `client.exe getinfo -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetInfo","params":[],"id":2}` |

##### Parameters
none

##### Returns

- `Coinbase`:`[]byte` - node address
- `CurrentBlockHeight`:`uint64` - current block height
- `HeaderHash`:`[]byte` - block hash

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetInfo","params":[],"id":1}' url

// Result
{
  "id":1,
  "jsonrpc":"2.0",
  "result": {
        "Coinbase": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad",
        "CurrentBlockHeight": 3,
        "HeaderHash": [ 0, 0, 1, 148, 195, 31, 225, 76, 137, 105, 252, 140, 64, 190, 74, 132, 239, 190, 190, 187, 92, 6, 43, 118, 135, 33, 63, 63, 44, 245, 139, 208 ]
    }
}
```
***

#### GetBalance

This method returns the account balance. If it is null then node address balance is returned.

| Type | Template|
|-------|-------|
| Go | `seele.GetBalance(account *common.Address, result *big.Int) error` |
| Console | `client.exe getbalance -t 0x<public address> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBalance","params":[string],"id":1}` |

##### Parameters

- `account`:`string` - wallet address

##### Returns

- `result`:`big.Int` - account balance

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetBalance","params":["0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 1800000000000
}
```
***

#### AddTx

This method submits a transaction to node.

| Type | Template|
|-------|-------|
| Go | `seele.AddTx(tx *types.Transaction, result *bool) error` |
| Console | `client.exe sendtx -a <rpc address> -m 0 -t 0x<public address> -f keyfile --fee 0` |
| RPC | `{"jsonrpc":"2.0","method":"seele.AddTx","params":[types.Transaction],"id":1}` |

##### Parameters

- `tx`:`types.Transaction` - transaction struct
- `from`:`types.Transaction.Data.From` - transaction 'from' address
- `to`:`types.Transaction.Data.To` - transaction 'to' address
- `amount`:`types.Transaction.Data.Amount` - transaction amount
- `nonce`:`types.Transaction.Data.AccountNonce` - transaction nonce
- `fee`:`types.Transaction.Data.Fee` - transaction fee

##### Returns

- `result`:`bool` - submission result

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.AddTx","params":[{"Data":{"From":"0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad","To":"0x4dd6881d13ab5152127533c5954e4e062eb4bb2dcd93becf4f4e9b1d2d69f1363eea0395e8e76a2716b033d1e3cc8da2bf24811b1e31a86ac8bcacca4c4b29bd","Amount":10,"AccountNonce":1,"Fee":1}}],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": true
}
```
***

#### GetAccountNonce

This method is used to obtain the nonce of the address

| 方式 | 模板|
|-------|-------|
| Go | `seele.GetAccountNonce(account *common.Address, nonce *uint64) error` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetAccountNonce","params":[string],"id":1}` |

##### Parameters

- `account`:`string` - 钱包地址

##### Returns

- `result`:`uint64` - nonce值

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetAccountNonce","params":["0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 0
}
```
***

#### GetBlockHeight

此方法获取最新的区块高度

| 方式 | 模板|
|-------|-------|
| Go | `seele.GetBlockHeight(input interface{}, height *uint64) error` |
| Console | `client.exe getblockheight -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBlockHeight","params":[],"id":1}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - 最新区块高度

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetBlockHeight","params":[],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 283
}
```
***

#### GetBlockByHeight

此方法根据区块高度获取区块内容

| 方式 | 模板|
|-------|-------|
| Go | `seele.GetBlockByHeight(request *GetBlockByHeightRequest, result *map[string]interface{}) error` |
| Console | `client.exe getblockbyheight --height -1 -f=true -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBlockByHeight","params":[GetBlockByHeightRequest],"id":1}` |

##### Parameters

- `request`:`GetBlockByHeightRequest` - 参数结构体
- `height`:`GetBlockByHeightRequest.Height` - 区块高度
- `fulltx`:`GetBlockByHeightRequest.FullTx` - 是否查询详细交易信息

##### Returns

- `creator`:`string` - 创建人地址
- `difficulty`:`big.Int` - 区块难度
- `hash`:`string` - 区块hash值
- `height`:`unit64` - 区块高度
- `nonce`:`unit64` - 区块nonce值
- `parentHash`:`string` - 前置区块hash
- `stateHash`:`string` - 状态树hash
- `timestamp`:`big.Int` - 时间戳
- `totalDifficulty`:`big.Int` - 总难度
- `transactions`:`array` - 交易数组
- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetBlockByHeight","params":[{"Height":-1,"FullTx":true}],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "creator": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad",
        "difficulty": 8392676,
        "hash": "0x0000005680a306b27f58d52fd17b644e6749a70166cbf041cac70aa66de51948",
        "height": 349,
        "nonce": 13902168418084607035,
        "parentHash": "0x000000a22278656e0d9366a851d3b24d8fb127f3ecef8f7db06ff711f71134b4",
        "stateHash": "0x61835bab15456ffd8c363d8aa32bbd591663d60facf961310d55702f55192eb4",
        "timestamp": 1527561216,
        "totalDifficulty": 3226525893,
        "transactions": [
            {
                "accountNonce": 0,
                "amount": 20000000000,
                "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "hash": "0xb627c9ea60df186c2b62e48e5bebe1b62297b12f877fe1b5807ec360a5c27b5e",
                "payload": "",
                "timestamp": 1527561216244197600,
                "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
            }
        ],
        "txHash": "0x6d1a429affacff430eeb1e12dd7d43b38258dec323f30093ab975be618435cc1"
    }
}
```
***

#### GetBlockByHash

此方法根据区块hash获取区块内容

| 方式 | 模板|
|-------|-------|
| Go | `seele.GetBlockByHash(request *GetBlockByHashRequest, result *map[string]interface{}) error` |
| Console | `client.exe getblockbyhash --hash <string> -f=true -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBlockByHash","params":[GetBlockByHashRequest],"id":1}` |

##### Parameters

- `request`:`GetBlockByHashRequest` - 参数结构体
- `hash`:`GetBlockByHashRequest.HashHex` - 区块hash
- `fulltx`:`GetBlockByHashRequest.FullTx` - 是否查询详细交易信息

##### Returns

- `creator`:`string` - 创建人地址
- `difficulty`:`big.Int` - 区块难度
- `hash`:`string` - 区块hash值
- `height`:`unit64` - 区块高度
- `nonce`:`unit64` - 区块nonce值
- `parentHash`:`string` - 前置区块hash
- `stateHash`:`string` - 状态树hash
- `timestamp`:`big.Int` - 时间戳
- `totalDifficulty`:`big.Int` - 总难度
- `transactions`:`array` - 交易数组
- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetBlockByHash","params":[{"HashHex":"0x000001cbec6ddf4b3f43ff638b0124970a08322bd3d3c69ebca5da9e3b83579a","FullTx":true}],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "creator": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad",
        "difficulty": 8221932,
        "hash": "0x000001cbec6ddf4b3f43ff638b0124970a08322bd3d3c69ebca5da9e3b83579a",
        "height": 487,
        "nonce": 14473953046803694613,
        "parentHash": "0x000000ba6cffa9c0632ef44c9c9de901e2c4490110388ebebc1e0788ed74ea74",
        "stateHash": "0x3d82e53aafce8796b85fea3bf8c8b0c08059937ea3fa7b8fa16aa081b53c9ace",
        "timestamp": 1527563559,
        "totalDifficulty": 4368747278,
        "transactions": [
            {
                "accountNonce": 0,
                "amount": 20000000000,
                "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "hash": "0x47084753d69f3916296a2d6e519e75319172efb543790a6fc15a9fa32fb545ad",
                "payload": "",
                "timestamp": 1527563558973477100,
                "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
            }
        ],
        "txHash": "0x2adac3badd4866567fb43d5e22ee498bc954c4d72a3d35297005bc6908b65b0a"
    }
}
```
***
### txpool
提供给内部进行交易池查询操作的RPC合集

***

#### GetBlockTransactionCountByHeight

此方法根据区块高度获取其交易池内的交易数量

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetBlockTransactionCountByHeight(height *int64, result *int) error` |
| Console | `client.exe getblocktxcountbyheight --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetBlockTransactionCountByHeight","params":[int64],"id":1}` |

##### Parameters

- `height`:`int64` - 区块高度

##### Returns

- `result`:`int` - 交易数量

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetBlockTransactionCountByHeight","params":[-1],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 1
}
```
***

#### GetBlockTransactionCountByHash

此方法根据区块hash获取其交易池内的交易数量

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetBlockTransactionCountByHash(blockHash *string, result *int) error` |
| Console | `client.exe getblocktxcountbyhash --hash <string> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetBlockTransactionCountByHash","params":[string],"id":1}` |

##### Parameters

- `blockHash`:`string` - 区块hash

##### Returns

- `result`:`int` - 交易数量

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetBlockTransactionCountByHash","params":["0x00000079273efb57790f902455c70c54f5ef2200978c157e69e638a0e28b0642"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 1
}
```
***

#### GetTransactionByBlockHeightAndIndex

此方法根据区块高度和交易索引获取交易内容

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetTransactionByBlockHeightAndIndex(request *GetTxByBlockHeightAndIndexRequest, result *map[string]interface{}) error` |
| Console | `client.exe gettxbyheightandindex --height -1 --index 0 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetTransactionByBlockHeightAndIndex","params":[GetTxByBlockHeightAndIndexRequest],"id":1}` |

##### Parameters

- `request`:`GetTxByBlockHeightAndIndexRequest` - 参数结构体
- `height`:`GetTxByBlockHeightAndIndexRequest.Height` - 区块高度
- `index`:`GetTxByBlockHeightAndIndexRequest.Index` - 交易索引

##### Returns

- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetTransactionByBlockHeightAndIndex","params":[{"Height":100,"Index":0}],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "accountNonce": 0,
        "amount": 20000000000,
        "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "hash": "0xcc4afbc007c3bed1bb981541d524e2eb6531de650971de5663d5d03d60d1299f",
        "payload": "",
        "timestamp": 1527505343072389600,
        "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
    }
}
```
***

#### GetTransactionByBlockHashAndIndex

此方法根据区块hash和交易索引获取交易内容

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetTransactionByBlockHashAndIndex(request *GetTxByBlockHashAndIndexRequest, result *map[string]interface{}) error` |
| Console | `client.exe gettxbyhashandindex --hash <string> --index 0 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetTransactionByBlockHashAndIndex","params":[GetTxByBlockHashAndIndexRequest],"id":1}` |

##### Parameters

- `request`:`GetTxByBlockHashAndIndexRequest` - 参数结构体
- `hash`:`GetTxByBlockHashAndIndexRequest.HashHex` - 区块hash
- `index`:`GetTxByBlockHeightAndIndexRequest.Index` - 交易索引

##### Returns

- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetTransactionByBlockHashAndIndex","params":[{"HashHex":"0x0000021697c76a6c68fa06d2f03c33c22db11b6b344d457c80d1c83ee82a8837","Index":0}],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "accountNonce": 0,
        "amount": 20000000000,
        "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "hash": "0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0",
        "payload": "",
        "timestamp": 1527573495023217300,
        "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
    }
}
```
***

#### GetTransactionByHash

此方法根据交易hash获取交易内容

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetTransactionByHash(txHash *string, result *map[string]interface{}) error` |
| Console | `client.exe gettransactionbyhash --hash <string> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetTransactionByHash","params":[string],"id":1}` |

##### Parameters

- `txHash`:`string` - 交易hash

##### Returns

- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetTransactionByHash","params":["0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "accountNonce": 0,
        "amount": 20000000000,
        "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "hash": "0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0",
        "payload": "",
        "timestamp": 1527573495023217300,
        "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
    }
}
```
***

#### GetPendingTransactions
此方法获取所有Pending状态的交易

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetPendingTransactions(input interface{}, result *[]map[string]interface{}) error` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetPendingTransactions","params":[string],"id":1}` |

##### Parameters
none

##### Returns

- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetPendingTransactions","params":[""],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "accountNonce": 0,
            "amount": 20000000000,
            "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
            "hash": "0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0",
            "payload": "",
            "timestamp": 1527573495023217300,
            "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
        }
    ]
    
}
```
***

#### GetReceiptByTxHash
此方法通过交易hash获取收据

| 方式 | 模板|
|-------|-------|
| Go | `txpool.GetReceiptByTxHash(txHash *string, result *map[string]interface{}) error` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetReceiptByTxHash","params":[string],"id":1}` |

##### Parameters
- `txHash`:`string` - 交易hash

##### Returns

- `result`:`string` - 交易结果
- `poststate`:`string` - 交易执行后state trie根hash
- `txhash`:`string` - 交易hash
- `contract`:`string` - 合约地址


##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetReceiptByTxHash","params":["0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0"],"id":1}' url
```

***

### download
提供给内部进行区块链节同步状态查询的RPC合集

***

#### GetStatus

此方法返回同步信息

| 方式 | 模板|
|-------|-------|
| Go | `download.GetStatus(input interface{}, info *SyncInfo) error` |
| RPC | `{"jsonrpc":"2.0","method":"download.GetStatus","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `Status`:`string` - 同步状态
- `Duration`:`string` - 同步持续时间(秒)
- `StartNum`:`uint64` - 同步开始块高度
- `Amount`:`uint64` - 同步价值
- `Downloaded`:`uint64` - 同步次数

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetStatus","params":[],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "Status": "NotSyncing",
        "Duration": "",
        "StartNum": 0,
        "Amount": 0,
        "Downloaded": 0
    }
}
```
***

### network
提供给内部进行网络节点相关查询的RPC合集

***

#### GetPeersInfo

此方法返回peer节点信息

| 方式 | 模板|
|-------|-------|
| Go | `network.GetPeersInfo(input interface{}, result *[]p2p.PeerInfo) error` |
| Console | `client.exe getpeersinfo -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetPeersInfo","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `id`:`string` - 节点ID
- `caps`:`array` - peer节点协议与版本数组
- `network`:`struct` - 网络访问地址集合
- `localAddress`:`string` - 本地地址
- `remoteAddress`:`string` - 远程地址
- `protocols`:`mao` - 节点集合，key为节点名称
- `version`:`struct` - 节点协议
- `difficulty`:`struct` - 节点难度
- `head`:`struct` - 节点当前区块hash值

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network.GetPeersInfo","params":[],"id":2}' url

// Result
{
	"jsonrpc": "2.0",
	"id": 2,
	"result": [{
		"id": "1",
		"caps": [
			"1/seele",
			"2/seele"
		],
		"network": {
			"localAddress": "127.0.0.1:55307",
			"remoteAddress": "127.0.0.1:55308"
		},
		"protocols": {
			"seele node1": {
				"version": 1,
				"difficulty": 18000000,
				"head": "0x0000005680a306b27f58d52fd17b644e6749a70166cbf041cac70aa66de51948"
			}
		}
	}]
}
```
***

#### GetPeerCount

此方法返回Peer节点数量

| 方式 | 模板|
|-------|-------|
| Go | `network.GetPeerCount(input interface{}, result *int) error` |
| Console | `client.exe getpeercount -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetPeerCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`int` - Peer节点数量

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network.GetPeerCount","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 0
}
```
***

#### GetNetworkVersion

此方法返回网络版本

| 方式 | 模板|
|-------|-------|
| Go | `network.GetNetworkVersion(input interface{}, result *uint64) error` |
| Console | `client.exe getnetworkversion -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetNetworkVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - 版本号

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network.GetNetworkVersion","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 1
}
```
***

#### GetProtocolVersion

此方法返回协议版本

| 方式 | 模板|
|-------|-------|
| Go | `network.GetProtocolVersion(input interface{}, result *uint) error` |
| Console | `client.exe getprotocolversion -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetProtocolVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - 版本号

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network.GetProtocolVersion","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 1
}
```
***
### miner
提供给内部进行矿机相关查询操作的RPC合集
***

#### Start

此方法用于根据传入线程数启动矿机

| 方式 | 模板|
|-------|-------|
| Go | `miner.Start(threads *int, result *string) error` |
| Console | `client.exe miner --start -t <miner threads num> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner.Start","params":[int],"id":2}` |

##### Parameters

- `threads`:`int` - 线程数

##### Returns

none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner.Start","params":[2],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": ""
}
```
***

#### Stop

此方法用于停止矿机

| 方式 | 模板|
|-------|-------|
| Go | `miner.Stop(input *string, result *string) error` |
| Console | `client.exe miner --stop -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner.Stop","params":[],"id":2}` |

##### Parameters

none

##### Returns

none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner.Stop","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": ""
}
```
***

#### Hashrate

此方法用于获取矿机共识的哈希率

| 方式 | 模板|
|-------|-------|
| Go | `miner.Hashrate(input *string, hashrate *uint64) error` |
| Console | `client.exe miner --gethashrate -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner.Hashrate","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - 哈希率

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner.Hashrate","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 406310
}
```
***
### debug
提供给内部进行调试相关的RPC合集
***

#### GetBlockRlp

此方法用于根据区块高度获取区块信息的rlp值

| 方式 | 模板|
|-------|-------|
| Go | `debug.GetBlockRlp(height *int64, result *string) error` |
| Console | `client.exe getblockrlp --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.GetBlockRlp","params":[int64],"id":2}` |

##### Parameters

- `height`:`int64` - 区块高度

##### Returns

- `result`:`string` - 区块信息的rlp值

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug.GetBlockRlp","params":[-1],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": "0xf901bea0000000a805c1de53aff606e374a7e42231b568076ad6ece170feec84cde1344cf8dba00000018d11370dca433d4af02a30251d7b0c51682d6ba2e844647941235be11db84023ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaada05994e666dcf114041f3568aa0d1a568a62df4d1b3bc72c885388dd1001cca9bea0687b0c6ef2c97e5c06fd78acacc38ffd0a7c4f179a662fcddd731b7dcdb8a134a0d192cafa6ea45d6e57521fc5d18fc837e3f77a2e27ab3a5360fc53c1b7b9657b838afeae81bd845b0d200f885890dc38cf9fcfa580f8bef8bca0a2dfe29f9ab98c022c4ce202e671f089c15520f47f4ff99c0293673c0bb21532f896b84000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000b84023ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad8504a817c80080808815331421444fd2d080c28080"
}
```
***

#### PrintBlock

此方法用于根据区块高度打印dump格式的区块信息

| 方式 | 模板|
|-------|-------|
| Go | `debug.PrintBlock(height *int64, result *string) error` |
| Console | `client.exe printblock --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.PrintBlock","params":[int64],"id":2}` |

##### Parameters

- `height`:`int64` - 区块高度

##### Returns

- `result`:`string` - 区块信息的dump格式

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug.PrintBlock","params":[-1],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": "(*types.Block)(0xc0421e9300)({\n HeaderHash: (common.Hash) (len=32 cap=32) \u0000\u0000\u0000C\u007fh\r\ufffdJ}>\ufffd\ufffd\ufffd\ufffd[=P\ufffd\f\ufffd\u0019\ufffd=\ufffd\ufffd1\u0018\t\u0095\r,\n Header: (*types.BlockHeader)(0xc0433dc200)({\n  PreviousBlockHash: (common.Hash) (len=32 cap=32) \u0000\u0000\u0000\u0016\ufffd\ufffd\u001e\u0001\u0013;\ufffd\ufffd}\ufffd\ufffd\ufffd\ufffd\ufffd\ufffd\u0018\ufffdat4G\b\ufffd\u001e\u0004٨\ufffd,\n  Creator: (common.Address) (len=64 cap=64) {\n   00000000  23 dd fb 54 a4 88 f9 06  cd b9 cb d2 57 ea c5 66  |#..T........W..f|\n   00000010  3a 4c 74 ba 25 61 9b b9  02 65 16 02 a4 49 1b e4  |:Lt.%a...e...I..|\n   00000020  ce 43 79 07 fc c5 67 b3  1b e6 74 6a 01 49 31 f4  |.Cy...g...tj.I1.|\n   00000030  67 0a c1 16 c0 01 0e 5b  eb 28 b0 dc e2 c6 ea ad  |g......[.(......|\n  },\n  StateHash: (common.Hash) (len=32 cap=32) f\ufffdrw\\\ufffd0\ufffdS\ufffd)\ufffdm\t\ufffd\u0012\ufffdٸ\u0019\ufffd\ufffd\ufffd\ufffd\ufffd\u0004\u0011\ufffdֈ\ufffd\ufffd,\n  TxHash: (common.Hash) (len=32 cap=32) \n\ufffd\ufffd\u000b\ufffd\ufffd\ufffd\ufffd~w<b\u0018G\ufffd\u0015K\ufffdc\u0014\ufffd\u001e\ufffd\ufffdp\n\ufffd<޸\ufffdR,\n  ReceiptHash: (common.Hash) (len=32 cap=32) \n2\ufffd\ufffd\ufffd3\ufffd\ufffdP\ufffd\ufffd\ufffd\ufffd\ufffd\ufffdn5\ufffd-\ufffd\u0012\ufffdM\ufffd\ufffd\\Qv\ufffd\u0010c%,\n  Difficulty: (*big.Int)(0xc0432a6180)(9060305),\n  Height: (uint64) 198,\n  CreateTimestamp: (*big.Int)(0xc0432a61a0)(1527587059),\n  Nonce: (uint64) 5489711655080887264,\n  ExtraData: ([]uint8) <nil>\n }),\n Transactions: ([]*types.Transaction) (len=1 cap=1) {\n  (*types.Transaction)(0xc0434ec210)({\n   Hash: (common.Hash) (len=32 cap=32) 0\u0003x4\ufffd\ufffd\bd\u0001\ny˓\ufffd\ufffdM\ufffd\ufffda\ufffdi\ufffd~u\ufffdzO]\ufffd>\u0005\ufffd,\n   Data: (*types.TransactionData)(0xc04219a300)({\n    From: (common.Address) (len=64 cap=64) {\n     00000000  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|\n     00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|\n     00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|\n     00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|\n    },\n    To: (*common.Address)(0xc04200a280)((len=64 cap=64) {\n     00000000  23 dd fb 54 a4 88 f9 06  cd b9 cb d2 57 ea c5 66  |#..T........W..f|\n     00000010  3a 4c 74 ba 25 61 9b b9  02 65 16 02 a4 49 1b e4  |:Lt.%a...e...I..|\n     00000020  ce 43 79 07 fc c5 67 b3  1b e6 74 6a 01 49 31 f4  |.Cy...g...tj.I1.|\n     00000030  67 0a c1 16 c0 01 0e 5b  eb 28 b0 dc e2 c6 ea ad  |g......[.(......|\n    }),\n    Amount: (*big.Int)(0xc04245c660)(20000000000),\n    AccountNonce: (uint64) 0,\n    Fee: (*big.Int)(0xc04245c680)(0),\n    Timestamp: (uint64) 1527587059938658300,\n    Payload: ([]uint8) {\n    }\n   }),\n   Signature: (*crypto.Signature)(0xc042182260)({\n    R: (*big.Int)(<nil>),\n    S: (*big.Int)(<nil>)\n   })\n  })\n }\n})\n"
}
```
***

#### GetTxPoolContent

此方法用于获取交易池内容

| 方式 | 模板|
|-------|-------|
| Go | `debug.GetTxPoolContent(input interface{}, result *map[string][]map[string]interface{}) error` |
| Console | `client.exe gettxpoolcontent -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.GetTxPoolContent","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`map` - 以地址为key,交易数组为值的map合集
- `accountNonce`:`unit64` - 账户nonce
- `amount`:`Int` - 交易金额
- `from`:`string` - 交易提供方
- `to`:`string` - 交易接收方
- `hash`:`string` - 交易hash
- `payload`:`array` - 交易payload
- `timestamp`:`string` - 交易时间戳

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug.GetTxPoolContent","params":[],"id":2}' url

// Result
{
    "jsonrpc":"2.0",
    "id":2,
    "result":{
        "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad":[
            {
                "accountNonce":0,
                "amount":20000000000,
                "from":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "hash":"0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0",
                "payload":"",
                "timestamp":1527573495023217300,
                "to":"0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
            },
            {
                "accountNonce":0,
                "amount":20000000000,
                "from":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "hash":"0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0",
                "payload":"",
                "timestamp":1527573495023217300,
                "to":"0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
            }
        ]
    }
}
```
***

#### GetTxPoolTxCount

此方法用于获取交易池交易数量

| 方式 | 模板|
|-------|-------|
| Go | `debug.GetTxPoolTxCount(input interface{}, result *uint64) error` |
| Console | `client.exe gettxpooltxcount -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.GetTxPoolTxCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - 交易数量

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug.GetTxPoolTxCount","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 0
}
```