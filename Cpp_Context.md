Context: The Context holds general state such as if the depth buffer is enabled. GLFW will need to be inited for Glfix to work, either you can set it up or have the Context create it for you. <br>

## Namespace: Context

## Structs
The Create Info
```C
struct ContextCreateInfo
{
//the settings
bool enableBlending = false, enableFaceCulling = false, enableDepthBuffer = false;

//the viewport size
uint32_t viewPortWidth = 800, viewPortHeight = 600;

//if GLFW needs to be inited by the Context
bool GLFWIsInit = true;
uint32_t openglMinorVer = 3, openglMajorVer = 3;
};
```
<br>
The Context Class <br>

```C
class Context
{
//vars
private:

bool depthBufferIsEnabled = false; //is needed when clearing the screen
void* window = nullptr; //stored only if it has to init GLFW
};
```

## Methods

### Create

```C
static Context* Create(ContextCreateInfo& info)
```
Definition: Creates a Context Pointer based on Create Info <br>
<br>
Return: Context* || The new Context pointer <br>
<br>
Params: ContextCreateInfo& || The Create Info for the Context <br>
<br>

### SCreate

```C
static std::unique_ptr<Context> SCreate(ContextCreateInfo& info)
```
Definition: Creates a Context Unique Pointer based on Create Info <br>
<br>
Return: std::unique_ptr<Context> || The new Context Unique Pointer <br>
<br>
Params: ContextCreateInfo& || The Create Info for the Context <br>
<br>

### Destroy

```C
void Destroy()
```
Definition: Destroys the Context <br>
<br>
Return: void <br>
<br>
Params: void <br>
<br>

### SetClearColor

```C
void SetClearColor(float r, float g, float b, float a) const
```
Definition: Sets the Clear Color <br>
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

### SetClearColor

```C
void SetClearColorVec4(float* color) const
```
Definition: Sets the clear color <br>
<br>
Return: void <br>
<br>
Params: float* || A 4 element float array that defines the clear color <br>
<br>

### Clear

```C
void Clear() const
```
Definition: Clears the screen <br>
<br>
Return: void <br>
<br>
Params: void <br>
<br>

### EnableFaceCulling

```C
void EnableFaceCulling(bool state) const
```
Definition: Enables or disables Face Culling <br>
<br>
Return: void <br>
<br>
Params: bool || The value to set the setting to <br>
<br>


### EnableBlending

```C
void EnableBlending(bool state) const
```
Definition: Enables or disables Blending <br>
<br>
Return: void <br>
<br>
Params: bool || The value to set the setting to <br>
<br>

### EnableDepthBuffer

```C
void EnableDepthBuffer(bool state)
```
Definition: Enables or disables the Depth Buffer <br>
<br>
Return: void <br>
<br>
Params: bool || The value to set the setting to <br>
<br>

### SetViewPort

```C
void SetViewPort(int32_t xPos, int32_t yPos, int32_t width, int32_t height) const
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

### GetWindow

```C
inline void* GetWindow() const { return window; }
```
Definition: Gets the internal window even if it's a nullptr. <br>
<br>
Return: void* || The window stored internally. <br>
<br>
Params: void <br>
<br>