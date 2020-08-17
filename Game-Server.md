# Basic Information
This object is the actual engine instance. Although the runtime is not fully visible and usable to the user, some functionalities are enabled allowing users to interact directly with the engine runtime or with the systems. This object contains the basic information and the startup of the game application. The reason why this object is called the "**GameServer**" is because this object occupies a full thread and all the other major systems are in different threads and are behaves more like servers. 
This object is responsible of initializing the game code, submitting system listeners which are required by the game, loading game modules, handling logins, and much more.

# References
**Only the user accessible functions/ methods are listed.**
|Return Type|Function/ Method|Parameters|Description|
|-----------|----------------|----------|-----------|
|`void`|`virtual void onStartup() {}`|NONE|This method is called once the engine starts to initialize. This is called prior to initializing any internal method. |
|`void`|`virtual void onInitializeStageOne()`|NONE|This method is called after initializing all the runtime systems.|
|`void`|`virtual void onInitializeStageTwo()`|NONE|This method is called right after initializing the services.|
|`void`|`virtual void onInitializeStageThree()`|NONE|This method is called right before entering the main loop.|
|`void`|`virtual void onBeginUpdate()`|NONE|This method is called once the engine enters a new main loop iteration.|
|`void`|`virtual void onUpdate(const F32 frameTime)`|The time taken to execute the old iteration.|This method is called right before updating the currently loaded module.|
|`void`|`virtual void onEndUpdate()`|NONE|This method will be called right before finishing the main loop iteration.|
|`void`|`virtual void onTerminate()`|NONE|On terminate method. This method is called right after termination the runtime systems.|
|`void`|`void setGameData(const DMKGameData& gameData)`|The game data structure|Set the game data.|
|`DMKGameData&`|`DMKGameData& getGameData() const`|NONE|Get the current game data.|
|`void`|`void loadGameModule(DMKGameModule* pModule)`|The game module to be loaded.|Load a game module. This method checks if a game module is currently active and if true, it terminates it and swaps it with the newly specified module.|
|`DMKGameModule*`|`DMKGameModule* getActiveGameModule() const`|NONE|Get the currently active module.|
|`DMKRenderer*`|`DMKRenderer* getRenderer() const`|NONE|Returns the currently active rendering engine.|
|`DMKClock&`|`DMKClock& getClock() const`|NONE|Get the active clock.|
|`DMKWindowHandle*`|`DMKWindowHandle* getCurrentWindowHandle() const`|NONE|Get the current window handle.|

## Example
<pre><code>
#include "GameServer.h"

class ExampleServer final : public Dynamik::DMKGameServer {
public:
    ExampleServer() = default;
    ~ExampleServer() = default;

    virtual void onStartup() override final {}
    virtual void onInitializeStageOne() override final {}
    virtual void onUpdate(const F32 frameTime) override final {}
    virtual void onTerminate() override final {}
};

// Setup entry point
DMK_SETUP_SERVER(ExampleServer)
</code></pre>

## Related
- [Game Module](https://github.com/DhirajWishal/DynamikEngine/wiki/Game-Module)
- [Game World](https://github.com/DhirajWishal/DynamikEngine/wiki/Game-World)