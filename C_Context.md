Glfix_Context: The Context holds general state such as if the depth buffer is enabled. GLFW will need to be inited for Glfix to work, either you can set it up or have the Context create it for you. <br>

## Namespace: Context

## Structs
The Create Info
```C
typedef struct
{
//the settings
bool enableBlending, enableFaceCulling, enableDepthBuffer;

//the viewport size
uint32_t viewPortWidth, viewPortHeight;

//if GLFW needs to be inited by the Context
bool GLFWIsInit;
uint32_t openglMinorVer, openglMajorVer;

} Glfix_Context_CreateInfo;
```
<br>
The Context Object <br>

```C
typedef struct
{
bool depthBufferIsEnabled; //is needed when clearing the screen
void* window; //stored only if it has to init GLFW
} Glfix_Context;
```

## Methods

### InitCreateInfo

```C
void Glfix_Context_InitCreateInfo(Glfix_Context_CreateInfo* info)
```
Definition: Sets the Create Info to default values. <br>
<br>
Return: void <br>
<br>
Params: Glfix_Context_CreateInfo* || The pointer to the Create Info for the Context <br>
<br>

### Create

```C
Glfix_Context* Glfix_Context_Create(Glfix_Context_CreateInfo* info)
```
Definition: Creates a Context based on Create Info <br>
<br>
Return: Glfix_Context* || The new Context pointer <br>
<br>
Params: Glfix_Context_CreateInfo* || The pointer to the Create Info for the Context <br>
<br>

### Destroy

```C
void Glfix_Context_Destroy(Glfix_Context* context)
```
Definition: Destroys the Context <br>
<br>
Return: void <br>
<br>
Params: Glfix_Context* || The pointer to the Context to destroy <br>
<br>

### SetClearColor

```C
void Glfix_Context_SetClearColor(float r, float g, float b, float a)
```
Definition: Sets the Clear Ccolor <br>
<br>
Return: void <br>
<br>
Params: float || The red value of the clear color <br>
<br>
Params: float || The green value of the clear color <br>
<br>
Params: float || The blue value of the clear color <br>
<br>
Params: float || The alpha value of the clear color <br>
<br>

### SetClearColorVec4

```C
void Glfix_Context_SetClearColorVec4(float* color)
```
Definition: Sets the clear color <br>
<br>
Return: void <br>
<br>
Params: float* || A 4 element float array that defines the clear color <br>
<br>

### Clear

```C
void Glfix_Context_Clear(Glfix_Context* context)
```
Definition: Clears the screen <br>
<br>
Return: void <br>
<br>
Params: Glfix_Context* || The Pointer to the Context. It is used to check if the depth buffer is enabled. <br>
<br>

### EnableFaceCulling

```C
void Glfix_Context_EnableFaceCulling(bool state)
```
Definition: Enables or disables Face Culling <br>
<br>
Return: void <br>
<br>
Params: bool || The value to set the setting to <br>
<br>


### EnableBlending

```C
void Glfix_Context_EnableBlending(bool state)
```
Definition: Enables or disables Blending <br>
<br>
Return: void <br>
<br>
Params: bool || The value to set the setting to <br>
<br>

### EnableDepthBuffer

```C
void Glfix_Context_EnableDepthBuffer(Glfix_Context* context, bool state)
```
Definition: Enables or disables the Depth Buffer <br>
<br>
Return: void <br>
<br>
Params: Glfix_Context* || The Context, stores the new state of the Depth Buffer for clearing. <br>
<br>
Params: bool || The value to set the setting to <br>
<br>

### SetViewPort

```C
void Glfix_Context_SetViewPort(int32_t xPos, int32_t yPos, int32_t width, int32_t height)
```
Definition: Sets the view port <br>
<br>
Return: void <br>
<br>
Params: int32_t || The X position of the view port. 0 will leave it where ever it was. <br>
<br>
Params: int32_t || The Y position of the view port. 0 will leave it where ever it was. <br>
<br>
Params: int32_t || The width of the view port. <br>
<br>
Params: int32_t || The height of the view port. <br>
<br>