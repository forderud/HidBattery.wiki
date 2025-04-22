**WARNING**: Incomplete instructions. I've so far been unable to reverse engineer the HidBatt driver to extract any useful information, except for the HID functions called.

Problem statement: Want to investigate if the `HidBatt` driver includes support for the `CycleCount` parameter or not.
![image](https://github.com/user-attachments/assets/de75b6cb-2820-4cf1-9822-f8e58bd88e89)

## Ghidra setup
Resources:
* [Ghidra](https://github.com/NationalSecurityAgency/ghidra/releases) download
* JDK: ??

Extra datatypes 
* Download `ntddk_64.gdt` from https://github.com/0x6d696368/ghidra-data/tree/master/typeinfo
* ~~https://github.com/eversinc33/ghidra-WDF-gdt~~ (untested)
* ~~https://github.com/Cisco-Talos/Windows-drivers-GDT-file~~ (untested)

## Ghidra support for HID types
**Problem**: [HidP_GetCaps](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getcaps) arguments not recognized.

**Action**: Update Ghidra [VisualStudio22_64.prf](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/Base/data/parserprofiles/VisualStudio22_64.prf) with `Hidclass.h` and regenerate the GDT file.

Documentation:
* https://medium.com/@clearbluejar/everyday-ghidra-ghidra-data-types-when-to-create-custom-gdts-part-1-143fe45777eb
* https://medium.com/@clearbluejar/everyday-ghidra-ghidra-data-types-creating-custom-gdts-from-windows-headers-part-2-39b8121e1d82

hidp_types.c:
```
#include <minwindef.h> // for HMODULE
#include <ntdef.h> // for USHORT
#include <hidusage.h> // for USAGE
#include <hidpi.h>
#include <hidclass.h>
#include <poclass.h> // for BATTERY_STATUS
```

generate.bat:
```
cl /P /EP /I "C:\Program Files (x86)\Windows Kits\10\Include\10.0.22621.0\km" hidp_types.c /D _WIN64 /D _AMD64_ /D AMD64 /showIncludes
```

Remove all __declspecs -> `__declspec\([^\)]+\)+` (Replace with empty string)

From Ghidra, select "File" -> "Parse C Source". Then make a new configuration that only includes `hidp_types.i`, select "x86 default 64 Visual Studio" as architecture. Press "Parse to File..." and create a new `hidp_types.gdt` file.
