# Why is sothis so slow?
Sothis uses a lot of JSON-RPC calls. This may cause your RPC provider to throttle you. It's recommended to use your own local node.       
If using `anvil` make sure you add the `--cups {REALL_HIGH_VALUE}` arg so anvil doesn't throttle itself.

If you aren't getting throttled, open an issue.

# Why is my node stuck on `evm_mine`?
This means that anvil/hardhat is querying your source_rpc for the state needed to replay the transactions. Sothis only sends transaction data to the node. The node then queries the necessary state to replay the block.

## My node is stuck at sending transactions/is really slow at sending transactions
You are getting throttled, check your source_rpc. If you aren't open an issue.

# Im getting a `Connection refused (os error 111)`!
This means that sothis can't connect/lost connection to *a* node(either the source_rpc, replay_rpc, or both). This can happen for a variety of reasons, but the most common ones are firewall, nodes not having open ports, or not running.

# I am getting a lot of warnings about entropy. What does this mean?