# Dynamik: Game Library
## Game Server

This object is the actual engine instance. Although the runtime is not fully visible and usable to the user, some functionalities are enabled allowing users to interact directly with the engine runtime or with the systems. This object contains the basic information and the startup of the game application. The reason why this object is called the "**GameServer**" is because this object occupies a full thread and all the other major systems are in different threads and are behaves more like servers. 
This object is responsible of initializing the game code, submitting system listeners which are required by the game, loading game modules, handling logins, and much more.