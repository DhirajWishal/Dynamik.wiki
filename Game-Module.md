# Basic Information

This object is considered as one game match (example: Capture the flag, Search and destroy, Battle Royale, ...). This object contains the logic based on the current player's perspective. This module contains the game world (inheritable).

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