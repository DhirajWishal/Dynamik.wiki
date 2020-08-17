# Basic Information

The engine stores shader information in objects named `DMKShaderModule`. When creating a module, users must specify the location of the shader and the code type (GLSL, HLSL or SPIR-V). Then the user can load the shader code from a file using the method `DMKShaderModule::loadCode(const STRING& path)`. Additionally, users are required to specify the input attributes of the shader using the structure `DMKShaderInputAttribute`. Data will be passed to the shader as defined by it. <br />
Uniform Buffers are attached to the shaders itself. This means that all the mesh objects bound to a single shader module will contain only one uniform buffer per mesh which is common to all. By using tools, users can compile shaders from one language to another at runtime (currently supports SPIR-V to GLSL and GLSL to SPIR-V).

## Example
<pre><code>
#include "Core/Objects/Resources/ShaderModule.h"

...
...

{
    Dynamik::DMKShaderModule vShader(Dynamik::DMKShaderLocation::DMK_SHADER_LOCATION_VERTEX, Dynamik::DMKShaderCodeType::DMK_SHADER_CODE_TYPE_SPIRV);
    vShader.loadCode(TEXT("\\Shaders\\vert.spv"));

    Dynamik::DMKUniformBuffer uniformVS(0);
    ...
    ...
    
    vShader.addUniform(uniformVS);
}
</code></pre>

### Related
- [Uniform Buffer](https://github.com/DhirajWishal/DynamikEngine/wiki/Uniform-Buffer)