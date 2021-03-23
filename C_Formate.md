Defines formates and data types used through out Opengl

### Namespace: Formate

## Enums

### Glfix_Formate

Defines the formates and data types used.
```C
typedef enum
{
Glfix_Formate_RGB = 0,
Glfix_Formate_RGBA,
Glfix_Formate_RGBA8,

Glfix_Formate_UByte
} Glfix_Formate;
```

## Methods

### GetNative

```C
int32_t Glfix_Formate_GetNative(Glfix_Formate type)
```

Definition: Converts a enum Glfix formate to the real Opengl data type. <br>
<br>
Return: int32_t || The Opengl Macros for types return ints. <br>
<br>
Pramas: Glfix_Formate || The type you want to convert