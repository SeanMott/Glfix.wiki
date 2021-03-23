Handles creating, binding, drawing, and destroying a Vertex Buffer

## Structs

### Vertex Buffer
The Vertex Buffer object
```C
typedef struct
{
//ids
uint32_t vertexBuffer, vertexArray;

//vertex data
float* vertices;
uint32_t size;
} Glfix_VertexBuffer;
```

## Methods

### CreateStatic
```C
Glfix_VertexBuffer* Glfix_VertexBuffer_CreateStatic(float* vertices, uint32_t size)
```

Definition: Creates a static Vertex Buffer <br>
<br>
Return: Glfix_VertexBuffer* || The pointer to new Vertex Buffer <br>
<br>
Params: float* || The buffer of vertices <br>
<br>
Params: uint32_t || The size of the vertice buffer in bytes <br>
<br>

### CreateDynamic
```C
Glfix_VertexBuffer* Glfix_VertexBuffer_CreateDynamic(uint32_t size)
```

Definition: Creates a dynamic Vertex Buffer <br>
<br>
Return: Glfix_VertexBuffer* || The pointer to new Vertex Buffer <br>
<br>
Params: uint32_t || The size of the vertice buffer in bytes <br>
<br>

### Destroy
```C
void Glfix_VertexBuffer_Destroy(Glfix_VertexBuffer* buffer);
```

Definition: destroys the Vertex Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_VertexBuffer* || The Vertex Buffer <br>
<br>

### Layout
```C
void Glfix_VertexBuffer_Layout(Glfix_VertexBuffer* buffer, Glfix_VertexLayout_Layout* layout);
```

Definition: sets a layout for a buffer, assumes the buffer has been bound. <br>
<br>
Return: void <br>
<br>
Params: Glfix_VertexBuffer* || The Vertex Buffer <br>
<br>
Params: Glfix_VertexLayout_Layout* || The layout to bind <br>
<br>

### Bind
```C
void Glfix_VertexBuffer_Bind(Glfix_VertexBuffer* buffer);
```

Definition: binds the Vertex Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_VertexBuffer* || The Vertex Buffer <br>
<br>

### Unbind
```C
void Glfix_VertexBuffer_Unbind();
```

Definition: unbinds the Vertex Buffer <br>
<br>
Return: void <br>
<br>
Params: void <br>
<br>

### SendData
```C
void Glfix_VertexBuffer_SendData(const void* data, uint32_t dataSize);
```

Definition: sends data to the currently bound Vertex Buffer <br>
<br>
Return: void <br>
<br>
Params: const void* || The data to send <br>
<br>
Params: uint32_t || The size of the data tin bytes <br>
<br>

### Draw
```C
void Glfix_VertexBuffer_Draw(Glfix_DrawType primitiveType, uint32_t startIndex, uint32_t vertexSize);
```

Definition: draws the bound Vertex Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_DrawType || They type of drawing to do <br>
<br>
Params: uint32_t || The index to start at in the buffer <br>
<br>
Params: uint32_t || The memory offset of the vertices to draw to <br>
<br>