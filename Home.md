--Glfix Run Down--
<br>
## Objects
Objects in Glfix are conposed of structs. They have a data struct (Glfix_XXX) and a Create Info struct (Glfix_XXX_CreateInfo).
```c
typedef struct
{
    uint8_t OpenglMinorVersion, OpenglMinorVersion;
    //ect
} Glfix_Context_CreateInfo;

typedef struct
{
    uint8_t OpenglMinorVersion, OpenglMinorVersion;
    void* window;
    //ect
} Glfix_Context;
```
Theses structs will be passed via pointer to methods and act as state and or hold data needed for that method to perform.<br>
## Docs
* Quick Start
* Context
* Vertex Array
* Vertex Buffer
* Index Buffer
* Texture
* Shader
* Frame Buffer

