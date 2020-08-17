# Basic Information

All the raw data of a game is submitted to the engine via entities. The engine has custom defined entities which are the used in different systems and may contain some functionalities. Users are to inherit from these basic entities to create their own complex entities with their own behavior controlled explicitly. User defined entities are not processed directly, thus the user is responsible of submitting them preferably via the `onInitializeEntities()` method in the `DMKGameWorld`. <br />
Entities are tied to the game world and uses an Entity-Component-System like structure to store them. The systems which use these entities contain a pointer to all the entity data and since their in arrays with their own type, the whole process of initializing, updating and terminating is made cache friendly (up to some extent). 


Some entities support instancing. This is the concept of adding multiple copies of the same object without copying the entity data over and over again. Instead a simple structure will be created containing some information about the parent entity and the instance. Example: The static entity is allowed to have instances. In this, the instance contains a name, position, rotation, scale and a pointer to the parent entity. <br />
The parent can alter all the information about all the instances but instances can only alter its own data. It cannot change the parent's data.

To avoid compile time  ambiguity errors, we recommend using the scope resolution operator ("::") to access the required inherited object's method or data. For example: ` void callParentHello() { Parent::callHello(); }`. <br />
To further improve this scenario, virtual methods contain the object's name at the end of the method name. For example: ` virtual void onInitializePlayer() {} `. In this case, the entity name is "**Player**".

## Example
<pre><code>
#include "GameLibrary/Entities/StaticModelEntity.h"
#include "GameLibrary/Entities/AudioControllerEntity.h"
#include "GameLibrary/Entities/PhysicalEntity.h"

class ExampleEntity final : 
    public Dynamik::DMKStaticModelEntity,        // Stores information about one single static model.
    public Dynamik::DMKAudioControllerEntity,    // Stores information about an audio controller.
    public Dynamik::DMKPhysicalEntity            // Stores information about the physical characteristics. Provides an interface for collision callbacks.
{
public:
    ExampleEntity() = default;
    ~ExampleEntity() = default;
    
    /* User defined method to initialize the entity. */
    void initialize() {}
    
    /* User defined method to update the entity. */
    void update(const F32 timeStep) {}

    /* User defined method to terminate the entity. */
    void terminate() {}

    /* Inherited from the Physical Entity class and is a collision callback. */
    virtual void onCollitionPhysical(PCollisionProperties cProperties, DMKPhysicalEntity* pCollidedEntity) override final {}
};
</code></pre>

### Related
- [Player Entity](https://github.com/DhirajWishal/DynamikEngine/wiki/Player-Entity)