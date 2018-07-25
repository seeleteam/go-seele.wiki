## Steps to join Seele Network  
Visit http://seelemonitor.net and choose any shard number to pick an IP address from the list seele_node_ip. Change the staticNodes field in node1.json, which can be found in `go-seele\cmd\node\config\`, with this new IP address. You can have 1 or more nodes as connection points. Each IP address in staticNodes should follow the format "ip:port", and for many addresses, should follow the format ["ip:port1","ip:port2"…] (see images below for examples). 
After editing is complete, you can [Getting Started With Seele](https://github.com/seeleteam/go-seele/wiki/Getting-Started-With-Seele) and immediately join Seele Network. 


  
```json
"p2p": {
    "privateKey":"0xf65e40c6809643b25ce4df33153da2f3338876f181f83d2281c6ac4a987b1479",
    "staticNodes": [],
    "address": "0.0.0.0:8057",
    "networkID": 1
  }    
        
                                          unchanged image 1
 

  "p2p": {
    "privateKey":"0xf65e40c6809643b25ce4df33153da2f3338876f181f83d2281c6ac4a987b1479",
    "staticNodes": ["ip:8057","ip1:8057"],
    "address": "0.0.0.0:8057",
    "networkID": 1
  }

                                           changed image 2
```
