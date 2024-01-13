# `cpprefl::TypeInfo`
`TypeInfo`'s are distinct from the other *Info classes (`ClassInfo`, `EnumInfo`, etc.). All types that are explicitly reflected or referenced implicitly by other reflected code will have a `TypeInfo`.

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