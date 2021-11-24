# Create an emulator

**Rules:**    
Every emulator must publicly inherit from the Emulator class found in /include/emulator.h    
The emulator can exist in any namespace, but its files must reside in a new folder (eg. `/chip8/`) with a separate `CMakeLists.txt`    
The main `CMakeLists.txt` needs to properly compile with your new `CMakeLists.txt` (addsubdirectory etc.) (refer to gb_tkp `CMakeLists.txt`)    
If you didn't make said emulator core, ask for permission from the owner first and copy the license files if needed
   
Assuming your emulator core is finished, you need to override the following functions:

## emulator.h
### Public
- `GetScreenData()`
- `HandleKeyDown()`
- `HandleKeyUp()`
- `LoadFromFile()`

### Private
 - `start_normal()`
 - `start_debug()`
 - `reset_normal()`
 - `reset_skip()`
 - `update()`
 
### Optional private
 - `v_log_state()`
 - `print()`

## emulator_factory.h
Create a specialization for `LoadRom()` that takes your emulator as a template parameter and does the necessary checks.

You also need to create a specialization for `PopulateTools()` and populate the `std::vector<std::unique_ptr<ImApplication>>&`  provided by Display (in case you want to add tools)