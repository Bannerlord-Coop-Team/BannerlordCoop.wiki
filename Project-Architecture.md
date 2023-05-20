In Bannerlord Coop exists 4 projects<br/>
![Projects](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/assets/15619189/e5e3ece6-3453-4142-8c8b-ef34e5ab2a34)

Coop.Core is the main portion of the project.
Manages all server and client interactions, dependency management, and 

Coop.Core and GameInterface are separate is to allow automated test of most of the mod without having to start the game.<br/>
![SystemTests](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/assets/15619189/5063c754-73e7-4c45-91e1-07c623ee0d5a)

## The Service Structure
Every domain (Client/Server/Common/etc.) will have a set of services. A service a collection of functionality for a given piece of the mod. For example, Kingdoms will have it's own service. In the Kingdom service, some of the main separation of functionality includes Handlers, Messages. 
**Handlers**
Handlers manage sending and receiving messages, both over the network and internally (through the message broker).


## Module Communication
Our mod uses event driven design, meaning we heavily use the observer pattern to create a reactive system.
To do this we use a **Message Broker** <br/>
![MessageBroker](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/assets/15619189/3df4c9cb-3c78-4470-b70d-2cec3022837f)

The message broker can be used to send messages between domains (Client/Server/Common/etc.) and even between services.

There are 3 different types of messages
- Command (Changes the state of the game or mod)
- Response (Response to a command, i.e. Success, Failure, or some other relevant information)
- Event (Something has happened without a command)

# GameInterface
The GameInterface project is responsible for interfacing, controlling game specific functionality, and managing Harmony patches.
This project should be as small as possible to allow for more testing on the Coop.Core side.
The service structure is slightly different here. <br/>
For the Kingdoms example
- Kingdom Service
  - Messages
  - Handlers
  - Interfaces
  - Patches
  
# Harmony
Harmony is used to add and remove functionality from the game.
You can utilize harmony to add functionality to the beginning or end of a method you are unable to change (i.e. any game method).
You are also able to entirely skip existing methods, but be careful if that method is returning something.
It is also possible to change anything inside the method but this is done through a transpiler and is fairly complex.

[See more about Harmony](https://harmony.pardeike.net/articles/basics.html)
