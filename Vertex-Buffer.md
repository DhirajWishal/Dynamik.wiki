# Basic Information

The engine stores a of its vertex data in the vertex buffer. This data structure is heap allocated using the vertex buffer layout defined by the user. The vertex format (the vector count in the form of R, G, B, A, the data type size in bits) is defined using the `DMKFormat` enum. 

Users are allowed to add data via an array but the vertex buffer needs to be initialized prior to copying data. 

Data can be retrieved by providing the index of the vertex. The method internally calculates the offset using the vertex layout and returns the pointer to it. 

## Example
<pre><code>
#include "Core/Objects/Resources/VertexBuffer.h"

...
...

{
    Dynamik::DMKVertexBuffer vBuffer;
    UI64 vertexCount = 1000;
    vBuffer.setLayout(Dynamik::DMKVertexLayout::createBasic());
vBuffer.initialize(vertexCount);

    ARRAY<F32> vertexData = { ... };
    vBuffer.setData(vertexData.data());
}
</code></pre>