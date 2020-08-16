# Basic Information

The player object is the player instance in the game. This entity is a listener of the `DMKPlayerController` which handles all the event callbacks available to this object. This object alone does not store any renderable qualities (renderable character data) but combining with an animated model entity or a static model entity, the player entity can contain renderable data. 


This entity also contains a camera module by default which can be defined externally by the user. The camera can be set to a relative position (the parent or reference location will be the player entity's location).


This entity does not support instancing on its own.

## Example
<pre><code>
#include "GameLibrary/Entities/PlayerEntity.h"
#include "GameLibrary/Entities/AnimatedModelEntity.h"
#include "GameLibrary/Entities/PhysicalEntity.h"

class ExampleEntity final : 
    public Dynamik::DMKPlayerEntity,
    public Dynamik::DMKAnimatedModelEntity,
    public Dynamik::DMKPhysicalEntity
{
public:
    ExampleEntity() = default;
    ~ExampleEntity() = default;
   
    /* Inherited from the Player Entity. */
    virtual void onInitializePlayer() override final {}

    /* Inherited from the Physical Entity class and is a collision callback. */
    virtual void onCollition(PCollisionProperties cProperties, DMKPhysicalEntity* pCollidedEntity) override final {}
};
</code></pre>