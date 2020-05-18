# Overview
![](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/doc/Architecture.png)
# Layers
## Network
- Offers basic network connection handling for server and clients. 
- Defines a protocol for client-server communication.
### Protocol
The protocol describes communication between client and server in multiple stages:
1. Establish a connection.
2. Exchange initial world state.
3. Keep the state in sync.
Detailed documentation about the protocol can be found in `Coop.Network.Protocol`.
## Multiplayer
- Implementation of protocol packet handlers.
- Connection state transitions for client & server.
- Network implementation using LiteNet.
## Mod
Handles everything interacting directly with game state or logic.
# Issues
- Layers should probably be represented as projects, not namespaces.
- Persistence should be refactored into a separate layer.