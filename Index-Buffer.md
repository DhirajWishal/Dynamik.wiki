# Basic Information

The index buffer is a custom designed structure which is dynamically re sizable and is designed to store index data of a given mesh. Users can add data to the structure without initializing it because the buffer can grow its size to store all of the necessary data. Users can also pre-initialize it to load data to it from an array.

Users are able to alter the size of the index but for now it is only allowed if the buffer is not initialized.

## Example
<pre><code>
#include "Core/Objects/Resources/IndexBuffer.h"

...
...

{
    ARRAY<UI8> indexData = { ... };

    Dynamik::DMKIndexBuffer iBuffer;
    iBuffer.setIndexSize(sizeof(UI8));
    iBuffer.initialize(indexData.size());
    iBuffer.setData(indexData.data());
}
</code></pre>