# Network Permissioning Feature

Smilo nodes can be configured to control which nodes can connect to and from. For simplicity this is managed at the individual node level using the --permissioned flag when starting the node.

When the --permissioned flag is set, the will read a file named `<data-dir>/permissioned-nodes.json`. This file should contain the whitelist of enodes that this node can connect to and accept connections from. 

When permissioning enabled, only the nodes that are listed in the permissioned-nodes.json can file become part of the network. If the --permissioned flag is set but the permissioned-nodes.json file is empty then this node can will not connect to any other node.

The permissioned-nodes.json file follows the below pattern:
```
[ 
"enode://testnode1@127.0.0.1:22000",
"enode://testnode2@127.0.0.1:22000",
"enode://testnode3@127.0.0.1:22000", 
]
```
Sample file:

```
[ 
  "enode://8f525069ddf324739614b9b374d0282572c8db04b23b09f654a8484e0d58a3cf63e40c7dc0f34bb5cf45de7a132589fbc1d712cfa455da49992c319f8936b66f@127.0.0.1:30300",
]
```