# Basic Information

The uniform buffer object is a unique object which is designed to store information about a single uniform buffer. Users are allowed to store any type of data given that the uniform buffer is initialized to the required type. 

Uniform buffers supports attributes. Which mean that users can define attributes which the uniform buffers contain and add data to any attribute by returning its location. Offsets are calculated internally for a given attribute.

All uniform buffers must be initialized prior to submitting them to a shader module.

## Example
<pre><code>
#include "Core/Objects/Resources/UniformBuffer.h"

...
...

{
    Dynamik::DMKUniformBuffer uniformBuffer(1); // Uniform buffer at binding 1
    uniformBuffer.addAttribute(TEXT("Model"), sizeof(Dynamik::Matrix4F));
    uniformBuffer.addAttribute(TEXT("View"), sizeof(Dynamik::Matrix4F));
    uniformBuffer.addAttribute(TEXT("Projection"), sizeof(Dynamik::Matrix4F));
    uniformBuffer.initialize();
}
</code></pre>