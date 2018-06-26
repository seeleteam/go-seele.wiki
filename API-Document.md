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
RPC collection provided for public for blockchain node and transaction manipulation.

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

This method is used to obtain the nonce of the address.

| Type | Template|
|-------|-------|
| Go | `seele.GetAccountNonce(account *common.Address, nonce *uint64) error` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetAccountNonce","params":[string],"id":1}` |

##### Parameters

- `account`:`string` - wallet address

##### Returns

- `result`:`uint64` - nonce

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

This method is used to obtain the latest block height.

| Type | Template|
|-------|-------|
| Go | `seele.GetBlockHeight(input interface{}, height *uint64) error` |
| Console | `client.exe getblockheight -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBlockHeight","params":[],"id":1}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - latest block height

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

This method is used to obtain the block content based on block height.

| Type | Template|
|-------|-------|
| Go | `seele.GetBlockByHeight(request *GetBlockByHeightRequest, result *map[string]interface{}) error` |
| Console | `client.exe getblockbyheight --height -1 -f=true -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBlockByHeight","params":[GetBlockByHeightRequest],"id":1}` |

##### Parameters

- `request`:`GetBlockByHeightRequest` - parameter struct
- `height`:`GetBlockByHeightRequest.Height` - block height
- `fulltx`:`GetBlockByHeightRequest.FullTx` - whether to inquire detailed transaction information 

##### Returns

- `creator`:`string` - creator address
- `difficulty`:`big.Int` - block difficulty
- `hash`:`string` - block hash
- `height`:`unit64` - block height
- `nonce`:`unit64` - block nonce
- `parentHash`:`string` - front block hash
- `stateHash`:`string` - state tree hash
- `timestamp`:`big.Int` - timestamp
- `totalDifficulty`:`big.Int` - total difficulty
- `transactions`:`array` - transaction array
- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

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

This method is used to obtain the block content based on block hash.

| Type | Template|
|-------|-------|
| Go | `seele.GetBlockByHash(request *GetBlockByHashRequest, result *map[string]interface{}) error` |
| Console | `client.exe getblockbyhash --hash <string> -f=true -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele.GetBlockByHash","params":[GetBlockByHashRequest],"id":1}` |

##### Parameters

- `request`:`GetBlockByHashRequest` - parameter struct
- `hash`:`GetBlockByHashRequest.HashHex` - block hash
- `fulltx`:`GetBlockByHashRequest.FullTx` - whether to inquire detailed transaction information

##### Returns

- `creator`:`string` - creator address
- `difficulty`:`big.Int` - block difficulty
- `hash`:`string` - block hash
- `height`:`unit64` - block height
- `nonce`:`unit64` - block nonce
- `parentHash`:`string` - front block hash
- `stateHash`:`string` - state tree hash
- `timestamp`:`big.Int` - timestamp
- `totalDifficulty`:`big.Int` - total difficulty
- `transactions`:`array` - transaction array
- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - timestamp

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
RPC collection provided for internal use for transaction pool inquiry manipulation.

***

#### GetBlockTransactionCountByHeight

This method is used to obtain the number of transactions in transaction pool based on block height.

| Type | Template|
|-------|-------|
| Go | `txpool.GetBlockTransactionCountByHeight(height *int64, result *int) error` |
| Console | `client.exe getblocktxcountbyheight --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetBlockTransactionCountByHeight","params":[int64],"id":1}` |

##### Parameters

- `height`:`int64` - block height

##### Returns

- `result`:`int` - number of transaction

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

This method is used to obtain the number of transactions in transaction pool based on block hash.

| Type | Template|
|-------|-------|
| Go | `txpool.GetBlockTransactionCountByHash(blockHash *string, result *int) error` |
| Console | `client.exe getblocktxcountbyhash --hash <string> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetBlockTransactionCountByHash","params":[string],"id":1}` |

##### Parameters

- `blockHash`:`string` - block hash

##### Returns

- `result`:`int` - number of transaction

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

This method is used to obtain the transaction content based on block height and transaction index.

| Type | Template|
|-------|-------|
| Go | `txpool.GetTransactionByBlockHeightAndIndex(request *GetTxByBlockHeightAndIndexRequest, result *map[string]interface{}) error` |
| Console | `client.exe gettxbyheightandindex --height -1 --index 0 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetTransactionByBlockHeightAndIndex","params":[GetTxByBlockHeightAndIndexRequest],"id":1}` |

##### Parameters

- `request`:`GetTxByBlockHeightAndIndexRequest` - parameter struct
- `height`:`GetTxByBlockHeightAndIndexRequest.Height` - block height
- `index`:`GetTxByBlockHeightAndIndexRequest.Index` - transaction index

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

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

This method is used to obtain the transaction content based on block hash and transaction index.

| Type | Template|
|-------|-------|
| Go | `txpool.GetTransactionByBlockHashAndIndex(request *GetTxByBlockHashAndIndexRequest, result *map[string]interface{}) error` |
| Console | `client.exe gettxbyhashandindex --hash <string> --index 0 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetTransactionByBlockHashAndIndex","params":[GetTxByBlockHashAndIndexRequest],"id":1}` |

##### Parameters

- `request`:`GetTxByBlockHashAndIndexRequest` - parameter struct
- `hash`:`GetTxByBlockHashAndIndexRequest.HashHex` - block hash
- `index`:`GetTxByBlockHeightAndIndexRequest.Index` - transaction index

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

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

This method is used to obtain the transaction content based on transaction hash.

| Type | Template|
|-------|-------|
| Go | `txpool.GetTransactionByHash(txHash *string, result *map[string]interface{}) error` |
| Console | `client.exe gettransactionbyhash --hash <string> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetTransactionByHash","params":[string],"id":1}` |

##### Parameters

- `txHash`:`string` - transaction hash

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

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
This method is used to obtain all the pending state transactions.

| Type | Template|
|-------|-------|
| Go | `txpool.GetPendingTransactions(input interface{}, result *[]map[string]interface{}) error` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetPendingTransactions","params":[string],"id":1}` |

##### Parameters
none

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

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
This method is used to obtain the receipt contents based on transaction hash.

| Type | Template|
|-------|-------|
| Go | `txpool.GetReceiptByTxHash(txHash *string, result *map[string]interface{}) error` |
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetReceiptByTxHash","params":[string],"id":1}` |

##### Parameters
- `txHash`:`string` - transaction hash

##### Returns

- `result`:`string` - transaction result
- `poststate`:`string` - state trie root hash after transaction execution
- `txhash`:`string` - transaction hash
- `contract`:`string` - contract address


##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetReceiptByTxHash","params":["0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0"],"id":1}' url
```

***

### download
RPC collection provided for internal use for inquiry of blockchain node synchronization state.

***

#### GetStatus

This method returns synchronization information.

| Type | Template|
|-------|-------|
| Go | `download.GetStatus(input interface{}, info *SyncInfo) error` |
| RPC | `{"jsonrpc":"2.0","method":"download.GetStatus","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `Status`:`string` - synchronization state
- `Duration`:`string` - synchronization duration(second)
- `StartNum`:`uint64` - synchronization initial block height
- `Amount`:`uint64` - synchronization value
- `Downloaded`:`uint64` - Synchronization number of times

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
RPC collection provided for internal use for inquiry of network node information.

***

#### GetPeersInfo

This method returns the peer node information.

| Type | Template|
|-------|-------|
| Go | `network.GetPeersInfo(input interface{}, result *[]p2p.PeerInfo) error` |
| Console | `client.exe getpeersinfo -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetPeersInfo","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `id`:`string` - node ID
- `caps`:`array` - peer node protocol and version array
- `network`:`struct` - network access address collection
- `localAddress`:`string` - local address
- `remoteAddress`:`string` - remote address
- `protocols`:`mao` - node collection, key is the node name
- `version`:`struct` - node protocal
- `difficulty`:`struct` - node difficulty
- `head`:`struct` - current block hash of the node 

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

This method returns the peer node quantity.

| Type | Template|
|-------|-------|
| Go | `network.GetPeerCount(input interface{}, result *int) error` |
| Console | `client.exe getpeercount -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetPeerCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`int` - Peer note quantity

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

This method returns the network version.

| Type | Template|
|-------|-------|
| Go | `network.GetNetworkVersion(input interface{}, result *uint64) error` |
| Console | `client.exe getnetworkversion -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetNetworkVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - version number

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

This method returns the protocol version.

| Type | Template|
|-------|-------|
| Go | `network.GetProtocolVersion(input interface{}, result *uint) error` |
| Console | `client.exe getprotocolversion -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network.GetProtocolVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - version number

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
RPC collection provided for internal use for inquiry of miner information.
***

#### Start

This method starts the miner based on number of threads input.

| Type | Template|
|-------|-------|
| Go | `miner.Start(threads *int, result *string) error` |
| Console | `client.exe miner --start -t <miner threads num> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner.Start","params":[int],"id":2}` |

##### Parameters

- `threads`:`int` - number of threads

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

This method stops the miner.

| Type | Template|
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

This method is used to obtain the hashrate of miner consensus.

| Type | Template|
|-------|-------|
| Go | `miner.Hashrate(input *string, hashrate *uint64) error` |
| Console | `client.exe miner --gethashrate -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner.Hashrate","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - hashrate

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
RPC collection provided for internal use for debugging.
***

#### GetBlockRlp

This method is used to obtain rlp value of block information based on block height.

| Type | Template|
|-------|-------|
| Go | `debug.GetBlockRlp(height *int64, result *string) error` |
| Console | `client.exe getblockrlp --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.GetBlockRlp","params":[int64],"id":2}` |

##### Parameters

- `height`:`int64` - block height

##### Returns

- `result`:`string` - rlp value of block information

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

This method is used to print block information in dump format based on block height.

| Type | Template|
|-------|-------|
| Go | `debug.PrintBlock(height *int64, result *string) error` |
| Console | `client.exe printblock --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.PrintBlock","params":[int64],"id":2}` |

##### Parameters

- `height`:`int64` - block height

##### Returns

- `result`:`string` - dump format of block information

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

This method is used to obtain the transaction pool content.

| Type | Template|
|-------|-------|
| Go | `debug.GetTxPoolContent(input interface{}, result *map[string][]map[string]interface{}) error` |
| Console | `client.exe gettxpoolcontent -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.GetTxPoolContent","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`map` - map collection in which address as key, transaction as value.
- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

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

This method is used to obtain the number of transactions of transaction pool.

| Type | Template|
|-------|-------|
| Go | `debug.GetTxPoolTxCount(input interface{}, result *uint64) error` |
| Console | `client.exe gettxpooltxcount -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.GetTxPoolTxCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - number of transaction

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