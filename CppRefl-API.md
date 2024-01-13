# Reflection Types
The following types exist in both C# and C++ code.
- `TypeInfo`: Information about any type that participates in reflection (see [below for more information](#cpprefltypeinfo)).
- `TypeInstanceInfo`: An instance of a type. Contains information about constness, whether or not something is an array or a pointer, etc.
- `ClassInfo`: Information about any class that is explicitly reflected.
- `EnumInfo`: Information about any enum that is explicitly reflected.
- `FieldInfo`: Information about reflected fields in a class.
- `FunctionInfo`: Information about reflected functions (both static and member).

# `cpprefl::TypeInfo`
Most `*Info` classes are only created at runtime when they are explicitly reflected. `TypeInfo`'s are distinct in that a type doesn't necessarily need to be explicitly reflected for their accompanying `TypeInfo` to be created. 

There are things you can't explicitly reflect, like builtins (`int`, `bool`, etc.) or 3rd party classes and enums. However, you may use these types as fields, function return values, and function argument types, therefore we need to create their `TypeInfo` data.

For example, take the following code:
```cpp
enum class REFLECTED MyEnum
{
    Value1,
    Value2
};

class REFLECTED MyClass
{
    GENERATED_REFLECTION_CODE()

public:
    int IntValue REFLECTED;
    std::vector<bool> REFLECTED;
    MyEnum EnumValue REFLECTED;
    std::map<char, long> MapValue;
};
```

The following types would all have `TypeInfo` instances:
- int
- std::vector<bool>
- MyEnum

Both `int` and `std::vector<bool>` are not explicitly reflected, but since they are used by a reflected field, the reflection system needs information about these types and therefore automatically creates their `TypeInfo`s.

However, even though std::vector is a class, it **does not** have a `ClassInfo` instance. This is because it was not explicitly reflected, and therefore creating a `ClassInfo` instance would have no use to the runtime. Do note that the reflection compiler does actually create a `ClassInfo` instance for `std::vector` and `std::vector<bool>`.