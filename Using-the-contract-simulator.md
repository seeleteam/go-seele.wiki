* We recommend that you should prepare a solc compiler before using the contract simulator.
* If you do not want to prepare the solc compiler, it is necessary to prepare a Remix [online](http://remix.ethereum.org/) environment or Remix local browser.

# Example
## Compile the contract simulator
The code is in `https://github.com/seeleteam/go-seele`
```git
git clone https://github.com/seeleteam/go-seele.git

cd go-seele/cmd/vm
go build
```
Copy the solc compiler to this path, and copy the solidity file in it too.

## A simple smart contract example
### Smart contract source code: 
simpleStorage.sol:
```solidity 
pragma solidity ^0.4.0;

contract SimpleStorage {
    uint storedData;
    function set(uint x) {
        storedData=x;
    }
    function get() constant returns(uint) {
        return storedData;
    }
}
```

### Create the contract in the simulator with solidity file
```
// Request
vm create -f simpleStorage.sol

// Response
Succeed to create contract!
Contract address: 0x9dfba51a3302c45310534a80bfc7874a09c10022
```
When a smart contract created successfully, the contract address will be stored.

## Call the contract in simulator
Use the global contract address (if -c not specified) and set(21) function to call contract.
```
// Request
vm call -m set 21

// Response
Succeed to call contract!
```

Verify the set function:
```
// Request
vm call -m get

// Response
Succeed to call contract!
Result (raw): [0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 21]
Result (hex): 0x0000000000000000000000000000000000000000000000000000000000000015
Result (big): 21
```

## A simple smart contract example that relies on Remix
### Smart contract source code: 
simpleStorage.sol
```solidity 
pragma solidity ^0.4.0;

contract SimpleStorage {
    uint storedData;
    function set(uint x) {
        storedData=x;
    }
    function get() constant returns(uint) {
        return storedData;
    }
}
```

### Create the contract in the simulator

Use Remix to compile the solidity file and create the compiled contract and get the Remix details' input.

```
0x608060405234801561001057600080fd5b5060df8061001f6000396000f3006080604052600436106049576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b114604e5780636d4ce63c146078575b600080fd5b348015605957600080fd5b5060766004803603810190808035906020019092919050505060a0565b005b348015608357600080fd5b50608a60aa565b6040518082815260200191505060405180910390f35b8060008190555050565b600080549050905600a165627a7a723058206fcb4357785ff859d73db0a765f50b1529e2887953c7ccb14034e6ac7c0871670029
```

Use the input hex string to create in simulator.
```
// Request
vm create -c 0x608060405234801561001057600080fd5b5060df8061001f6000396000f3006080604052600436106049576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b114604e5780636d4ce63c146078575b600080fd5b348015605957600080fd5b5060766004803603810190808035906020019092919050505060a0565b005b348015608357600080fd5b50608a60aa565b6040518082815260200191505060405180910390f35b8060008190555050565b600080549050905600a165627a7a723058206fcb4357785ff859d73db0a765f50b1529e2887953c7ccb14034e6ac7c0871670029

// Response
Succeed to create contract!
Contract address: 0x7729861639f2a54efa89b0e4095303bb464b0012
```

### Call the contract in simulator

Use Remix to call the contract set function, the number is 21 and get the Remix details' input.
```
0x60fe47b10000000000000000000000000000000000000000000000000000000000000015
```

Use the create contract returns address and the input hex string to call set(21).
```
// Request
vm call -c 0x7729861639f2a54efa89b0e4095303bb464b0012 -i 0x60fe47b10000000000000000000000000000000000000000000000000000000000000015

// Response
Succeed to call contract!
```

Use Remix to call the contract get function and get the Remix details' input.
```
0x6d4ce63c
```

Verify the set function.
```
// Request
vm call -c 0x7729861639f2a54efa89b0e4095303bb464b0012 -i 0x6d4ce63c

// Response
Succeed to call contract!
Result (raw): [0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 21]
Result (hex): 0x0000000000000000000000000000000000000000000000000000000000000015
Result (big): 21
```

