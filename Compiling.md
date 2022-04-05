Compiling is pretty simple.

Clone the source with submodules:
`git clone --recurse-submodules -j8 https://github.com/OFFTKP/TKPEmu.git`

Enter the new directory:
`cd TKPEmu`

Configure:
`cmake -S TKPEmu -B TKPEmu/build`

Build:
`cmake --build TKPEmu/build`

After build is done, your executable will appear in `./TKPEmu/build/TKPEmu`