### Setup
Clone or submodule the core repository: `https://github.com/hydra-emu/core`    
In a source file that will define the hydras core functions (for example `hydra_core.cpp`), include `core.hxx`    

### The hydra core class
You will need a class that inherits from `hydra::IBase`. This is the base interface that all hydra cores inherit from. Every other interface is optional.

You will also need to add the `HYDRA_CLASS` macro to your class. It defines a bunch of boilerplate functions while performing some compile time type checks on your class. Namely it defines the `hasInterface` and `as<InterfaceName>` methods. This is done in order to upcast to the interfaces the frontend would need to use without usage of dynamic_cast, since RTTI is not well defined and is different across compilers.

Each interface is an abstract class, so you will need to define some of its methods.

Example implementation:

```cpp
class MyEmulator : public hydra::IBase
{
    HYDRA_CLASS
public:
    bool loadFile(const char* type, const char* path) override;
    void reset() override;
    Size getNativeSize() override;
    void setOutputSize(Size size) override;
};
```

That's all you need for a minimal hydra core! Of course, it will not have any audio, video or input. But it will appear in the core list and if you specified an extension using the global `getInfo` function, it will exist in the filepicker!

This is where the rest of the interfaces come in. You can add more by inheriting more in your emulator class.

You will need a Rendered interface. There's currently 2: `ISoftwareRendered` and `IOpenGlRendered`, but there's plans to add `IVulkanRendered` in the future.

You will also need a Driven interface. There's currently 1: `IFrontendDriven` which means the frontend drives the emulator loop, but there's plans to add `IEmulatorDriven` which will allow the emulator to have its own main loop.

For audio, you will need the `IAudio` interface. For input, you will need the `IInput` interface.

With these 4 interfaces, your emulator is now a hydra core! There's more interfaces you can add to give users extra features if your emulator supports them. For example `ICheat` for cheat code support, `ISaveState` for save states, `IRewind` for rewinding feature, `IMultiplayer` for support for multiple input configurations and players, and more!

### Global functions
You will need a definition for the 3 exported global functions - `createEmulator`, `destroyEmulator` and `getInfo`

Example definitions:    
```cpp
hydra::IBase* createEmulator()
{
    return new MyEmulator;
}
```

```cpp
void destroyEmulator(hydra::IBase* handle)
{
    delete handle;
}
```

```cpp
const char* getInfo(hydra::InfoType type)
{
    switch(type)
    {
        case hydra::InfoType::CoreName: return "MyCoreName";
        case hydra::InfoType::Author: return "Me!";
        // etc...
        default: return nullptr;
    }
}
```
