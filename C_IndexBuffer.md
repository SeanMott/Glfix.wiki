Handles creating, binding, drawing, and destroying a Index Buffer

## Structs

### Index Buffer
The Index Buffer object
```C
typedef struct
{
uint32_t id; //the id for the obejct
uint32_t* indices; //the buffer of indices
uint32_t count; //the number of indices
}Glfix_IndexBuffer;
```

## Methods

### CreateStatic
```C
Glfix_IndexBuffer* Glfix_IndexBuffer_CreateStatic(uint32_t* indices, uint32_t count)
```

Definition: Creates a static Index Buffer <br>
<br>
Return: Glfix_IndexBuffer* || The pointer to new Index Buffer <br>
<br>
Params: uint32_t* || The buffer of indices <br>
<br>
Params: uint32_t || The number of indices will be multiplied by the sizeof(uint32_t) <br>
<br>

### CreateDynamic
```C
Glfix_IndexBuffer* Glfix_IndexBuffer_CreateDynamic(uint32_t count)
```

Definition: Creates a dynamic Index Buffer <br>
<br>
Return: Glfix_IndexBuffer* || The pointer to new Index Buffer <br>
<br>
Params: uint32_t || The number of indices will be multiplied by the sizeof(uint32_t) <br>
<br>

### Destroy
```C
void Glfix_IndexBuffer_Destroy(Glfix_IndexBuffer* buffer);
```

Definition: destroys the Index Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_IndexBuffer* || The Index Buffer <br>
<br>

### Bind
```C
void Glfix_IndexBuffer_Bind(Glfix_IndexBuffer* buffer);
```

Definition: binds the Index Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_IndexBuffer* || The Index Buffer <br>
<br>

### Unbind
```C
void Glfix_IndexBuffer_Unbind();
```

Definition: unbinds the Index Buffer <br>
<br>
Return: void <br>
<br>
Params: void <br>
<br>

### Draw
```C
void Glfix_IndexBuffer_Draw(Glfix_DrawType primitiveType, uint32_t startIndex, uint32_t indexCount);
```

Definition: draws the bound Index Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_DrawType || They type of drawing to do <br>
<br>
Params: uint32_t || The index to start at in the buffer <br>
<br>
Params: uint32_t || The number of indices to draw to <br>
<br>