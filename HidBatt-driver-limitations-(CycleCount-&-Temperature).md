**Problem**: The HidBatt driver doesn't seem to parse the `CycleCount` & `Temperature` parameters.


## Ideas
1. Ask Microsoft to improve their HidBatt driver: https://aka.ms/AAu4w9g , https://aka.ms/AAu4w8p
1. Make a small `Battery` upper filter driver for intercepting `IOCTL_BATTERY_QUERY_INFORMATION` calls with `BatteryInformation` and adjust the reported `CycleCount` based on a HID UsageID=0x6B query.
1. Make an alternative full `Battery` driver that _also_ parses the `CycleCount` parameter.


## Driver development resources
[Writing Battery Miniclass Drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/battery/writing-battery-miniclass-drivers)

[DriverEntry](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/driverentry-for-kmdf-drivers) signature:
```
NTSTATUS DriverEntry(
  _In_ PDRIVER_OBJECT  DriverObject,
  _In_ PUNICODE_STRING RegistryPath
);
```

## HidBatt driver details

### Windows 10 22H2
HidBatt.inf:  
```
[Version]
Signature="$WINDOWS NT$"
Class=Battery
ClassGuid={72631e54-78a4-11d0-bcf7-00aa00b7b32a}
Provider=%MSFT%
DriverVer = 06/21/2006,10.0.19041.1

[SourceDisksNames]
3426=windows cd

[SourceDisksFiles]
hidbatt.sys = 3426

[DestinationDirs]
DefaultDestDir = 12

[ControlFlags]
BasicDriverOk = *
ExcludeFromSelect = *

[Manufacturer]
%MSFT%=Microsoft,NTamd64

[Microsoft.NTamd64]
%HID_DEVICE_BATTERY.DeviceDesc% = HidBatt_Inst,HID_DEVICE_UP:0084_U:0004

[HidBatt_Inst]
CopyFiles = HidBattInstCopyFiles
Include = battery.inf
Needs = Battery_Inst

[HidBattInstCopyFiles]
hidbatt.sys,,,0x100

[HidBatt_Inst.Services]
AddService=HidBatt,%SPSVCINST_ASSOCSERVICE%,HidBatt_Service_Inst

[HidBatt_Service_Inst]
DisplayName    = %HidBatt.SvcDesc%
ServiceType    = %SERVICE_KERNEL_DRIVER%
StartType      = %SERVICE_DEMAND_START%
ErrorControl   = %SERVICE_ERROR_NORMAL%
ServiceBinary  = %12%\HidBatt.sys

[strings]
;Localizable Strings
MSFT                     = "Microsoft"
HID_DEVICE_BATTERY.DeviceDesc = "HID UPS Battery"
HidBatt.SvcDesc          = "HID UPS Battery Driver"

;Non-Localizable Strings
SPSVCINST_ASSOCSERVICE   = 0x00000002
SERVICE_KERNEL_DRIVER    = 1
SERVICE_DEMAND_START     = 3
SERVICE_ERROR_NORMAL     = 1
```

The corresponding `HidBatt.sys` 38.5 KB file has version 10.0.19041.1 and was signed by Microsoft on 2019-12-07.


### Windows 11 24H2
HidBatt.inf:  
```
[Version]
Signature="$WINDOWS NT$"
Class=Battery
ClassGuid={72631e54-78a4-11d0-bcf7-00aa00b7b32a}
Provider=%MSFT%
PnpLockdown=1
DriverVer = 06/21/2006,10.0.26100.1150

[SourceDisksNames]
3426=windows cd

[SourceDisksFiles]
hidbatt.sys = 3426

[DestinationDirs]
HidBattInstCopyFiles = 12

[ControlFlags]
BasicDriverOk = *
ExcludeFromSelect = *

[Manufacturer]
%MSFT%=Microsoft,NTamd64

[Microsoft.NTamd64]
%HID_DEVICE_BATTERY.DeviceDesc% = HidBatt_Inst,HID_DEVICE_UP:0084_U:0004

[HidBatt_Inst]
CopyFiles = HidBattInstCopyFiles
Include = battery.inf
Needs = Battery_Inst

[HidBattInstCopyFiles]
hidbatt.sys,,,0x100

[HidBatt_Inst.Services]
AddService=HidBatt,%SPSVCINST_ASSOCSERVICE%,HidBatt_Service_Inst

[HidBatt_Service_Inst]
DisplayName    = %HidBatt.SvcDesc%
ServiceType    = %SERVICE_KERNEL_DRIVER%
StartType      = %SERVICE_DEMAND_START%
ErrorControl   = %SERVICE_ERROR_NORMAL%
ServiceBinary  = %12%\HidBatt.sys

[strings]
;Localizable Strings
MSFT                     = "Microsoft"
HID_DEVICE_BATTERY.DeviceDesc = "HID UPS Battery"
HidBatt.SvcDesc          = "HID UPS Battery Driver"

;Non-Localizable Strings
SPSVCINST_ASSOCSERVICE   = 0x00000002
SERVICE_KERNEL_DRIVER    = 1
SERVICE_DEMAND_START     = 3
SERVICE_ERROR_NORMAL     = 1
```

The corresponding `HidBatt.sys` 73.4 KB file has version 10.0.26100.1150 and was signed by Microsoft on 2024-07-03.


### HID functions called (based on Win10 22H2 version)
Kernel-mode `HidP_Xxx` functions:
* [HidP_GetCaps](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getcaps) - get HID collection capabilities
* [HidP_GetLinkCollectionNodes](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getlinkcollectionnodes)
* [HidP_MaxUsageListLength](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_maxusagelistlength) - max # of usages for a HID report
* [HidP_GetUsageValue](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getusagevalue)
* [HidP_SetUsageValue](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_setusagevalue)
* [HidP_GetUsages](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getusages) - get list of all usages that are set to ON
* [HidP_GetButtonCaps](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getbuttoncaps)
* [HidP_GetValueCaps](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/hidpi/nf-hidpi-hidp_getvaluecaps)

User-mode `HidD_Xxx` functions are _not_ available from drivers.
