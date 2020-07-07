# Overview
![](https://i.imgur.com/ejrypIx.png)

# Intro
Once a connection is established, client & server can exchange arbitrary data using two different packet type `Network.Protocol.EPacket`. Which packet to use depends on the amount of data, frequency of updates and intended use case.

# `EPacket.Sync`
Contain an arbitrary payload of `byte[]` which is relayed to `ISaveData::Receive` (TODO: rename class to better represent its use). 
- Support arbitrary payload sizes.
- Reliable transmission, packets always arrive unless the client disconnects completely.
- Have to be sent explicitly.

# `EPacket.Persistence`
Used by the persistence library (Railgun) for internal communication.
- Changes are detected & synchronized automatically.
- Changes are applied on the same tick on every client.
- Should only be used with small payload sizes (a few bytes per transferable object).
- States are delta encoded.
- Supports bit level compression.

## Railgun
### RailEntity
An entity describes an arbitrary object in the game world that is associated with a `RailState`. Entities are always created on the server an then synchronized to alle clients.

### RailState
Contains all data that is to be synchronized through Railgun. Properties to synchronized are annotated using `RailgunNet.Logic.MutableAttribute` or `RailgunNet.Logic.ImmutableAttribute`.
* Mutable: Sent whenever the property on the server differs from the clients view (delta encoded).
* Immutable: Sent once on creation, changes will not be synchronized afterwards.

### RailController
The controller is the owner of an entity. A client may no change an entities state unless it is the controller of that entity. The server has authoritative control, meaning it can change state regardless of who controls an entity. The default controller is the server.

### RailEvent
Events are sent from the client to the server in order to request some sort of action, for example changing the global game speed. The server may ignore received events. Events can be dropped if the client is unabled to send them in a defined time frame.
