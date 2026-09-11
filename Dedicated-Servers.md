# Dedicated Servers

Install the combined `.mcaddon` into the target world, add its BP and RP UUID/version entries to the world's active pack JSON files, and distribute the Resource Pack to connecting clients. Use Bedrock 26.30 or later. Both linked packs are required.

The BDS console supports:

```text
andy_trades:status
andy_trades:set <enabled|inventory|activity|observations> <true|false>
andy_trades:reset
andy_trades:menu
```

`status` prints current world settings. `set` changes one feature. `reset` restores defaults. `menu` prints command help when called from the console. The same `menu` command opens a form when issued by a current in-game operator.

Commands are registered through stable Script API with `cheatsRequired: false`. Only the BDS console and current operator players are accepted; command blocks and initiated command sources are rejected. Require clients to accept the Resource Pack so future tiers display consistently.
