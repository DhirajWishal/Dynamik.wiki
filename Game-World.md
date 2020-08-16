# Basic Information

The game world holds information about one game world/ map. All of the data in this is submitted using Entities and Light Components. This allows one module to switch between game worlds at runtime. <br />
All the entity initialization are done in this object. Some helper methods are provided to facilitate this process.

## Example
<pre><code>
#include "GameLibrary/GameWorld.h"

class ExampleWorld final : public Dynamik::DMKGameWorld {
public:
    ExampleWorld() = default;
    ~ExampleWorld() = default;

    virtual void initialize() override final {}
    virtual void onInitializeEntities() override final {}
    virtual void onUpdate(const F32 timeStep) override final {}
};
</code></pre>