Sample code for parsing IOCTL code fields:
```
/** DOC: https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/defining-i-o-control-codes */
void ParseIOCTL(ULONG ioctl) {
    BYTE transferType = ioctl & 0x03; // 2 bits
    USHORT functionCode = (ioctl >> 2) & 0x07FF; // 11 bits
    BYTE custom = (ioctl >> 13) & 0x01; // 1 bit
    BYTE requiredAccess = (ioctl >> 14) & 0x03; // 2 bits
    USHORT deviceType = (ioctl >> 16) & 0x7FFF; // 15 bits
    BYTE common = (ioctl >> 31); // 1 bit
}
```