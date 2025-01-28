## DriverEntry
[Signuaure](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/driverentry-for-kmdf-drivers):
```
NTSTATUS DriverEntry(
  _In_ PDRIVER_OBJECT  DriverObject,
  _In_ PUNICODE_STRING RegistryPath
);
```

## HID functions called
* HidP_GetCaps
* HidP_GetLinkCollectionNodes
* HidP_GetUsageValue
* HidP_MaxUsageListLength
* HidP_GetUsages
* HidP_SetUsageValue
* HidP_GetButtonCaps
* HidP_GetValueCaps
