Battles network is a pure P2P instance based network.
![An image should be here](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/missions-battles/Images/BattlesNetwork.png)
NOTE: The CoopServer only manages the creation and deletion of instances, no network traffic is transmitted through the server.

## [IPacket](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/missions-battles/source/Coop.Tests/Mission/DistributedP2P_Test.cs#L33) and [IPacketHander](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/missions-battles/source/Coop.Tests/Mission/DistributedP2P_Test.cs#L48)

IPackets are meant to be used to transfer any type of data using any type of reliability.

See this [Example](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/missions-battles/source/Coop.Tests/Mission/DistributedP2P_Test.cs#L65) for assistance with implementation.

## Network Messages

Network messages are meant to be used for reliable events, i.e. adding and deleting entities.

See this [Example](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/missions-battles/source/Coop.Tests/Mission/MessageBroker_Test.cs#L84) for how to use network messages.