# Create an emulator
Every emulator needs to publicly inherit from Emulator class found in /include/emulator.h    
Assuming your emulator core is finished, you need to override the following functions:

## emulator.h
### Public:
- `GetScreenData()`
- `HandleKeyDown()`
- `HandleKeyUp()`
- `LoadFromFile()`

### Private:
 - `start_normal()`
 - `start_debug()`
 - `reset_normal()`
 - `reset_skip()`
 - `update()`
 
### Optional private:
 - `v_log_state()`
 - `print()`

## emulator_factory.h
Create a specialization for `LoadRom()` that takes your emulator as a template parameter and does the necessary checks.

You also need to create a specialization for `PopulateTools()` and populate the `std::vector<std::unique_ptr<ImApplication>>&`  provided by Display (in case you want to add tools)