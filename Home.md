Glfix is a Opengl wrapper library. It can be compiled as both a C and C++ lib. This Wiki contains the API for both C and C++. C API will have a C_ at the start. C++ will have a Cpp_. <br>
<br>
### Create Info
Like Vulkan, Create Info structs will need to be passed to the Create function of a object.
```C
typedef struct
{
  uint32_t OpenglMajorVer, OpenglMinorVer;
  //ect
} Glfix_Context_CreateInfo;
```
```C
//C
Glfix_Context_CreateInfo info;
Glfix_Context* context = Glfix_Context_Create(&info);

//C++
Glfix::ContextCreateInfo info;
Glfix::Context* context = Glfix::Context::Create(&info);
std::unique_ptr<Glfix::Context> context = Glfix::Context::SCreate(&info); //smart pointer version
```