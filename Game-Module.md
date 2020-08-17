# Basic Information

This object is considered as one game match (example: Capture the flag, Search and destroy, Battle Royale, ...). This object contains the logic based on the current player's perspective. This module contains the game world (inheritable).

## References
|Return Type|Function/ Method|Parameters|Description|
|-----------|----------------|----------|-----------|
|`void`|`virtual void onLoad()`|NONE|This method is called once the module is loaded.|
|`void`|`virtual void onInitialize()`|NONE|This method is intended to use to initialize the internals of the module.|
|`void`|`virtual void onUpdate(const DMKEventPool* pEventPool)`|The event pool structure.|This method is called once every main loop iteration and is intended to use to update the module internals.|
|`void`|`virtual void onUnoad()`|NONE|This method is called prior to unloading the module.|
|`void`|`virtual void onSubmitDataToSystems()`|NONE|Users are allowed to create their own components but are required to send their data to the relevant systems using the primitives which those systems require. For example, the rendering engine expects mesh objects to create a proper renderable object. For this, all the user defined renderable components must submit their mesh objects via this method. As an optimization, submit all the mesh objects in one command. These custom made components are allowed to be added to an entity using the component system. This method will be called after submitting all of the internally defined components.|
|`DMKGameWorld*`|`DMKGameWorld* getCurrentGameWorld() const`|NONE|Get the current game world.|
|`void`|`void updateEntities(F32 timeStep)`|The time step taken by the current iteration.|Update all the entities in the game world.|
|`void`|`template<class WORLD> DMK_FORCEINLINE void createUserGameWorld(const WORLD& world = DefaultWorld())`|Load a user defined game world.|Allocates a user defined Game World and initializes it.|
|`DMKGameServer*`|`DMKGameServer* getGameServer() const`|NONE|Get the game server which the module is currently active.|
|`void`|`void setGameServer(const DMKGameServer* pServer)`|The currently active game server pointer.|Set the game server which the module is begin played on.|
|`void`|`void setScore(const F32 score)`|The score of the current module.|Set the score of the game.|
|`const F32`|`const F32 getScore() const`|NONE|Get the current score of the game.|

## Example
<pre><code>
#include "GameLibrary/GameModule.h"

class ExampleModule final : public Dynamik::DMKGameModule {
public:
    ExampleModule() = default;
    ~ExampleModule() = default;

    virtual void onInitialize() override final {}
    virtual void onUpdate(const DMKEventPool* pEventPool) override final {}
};
</code></pre>