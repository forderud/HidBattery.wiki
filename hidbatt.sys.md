
![image](https://github.com/user-attachments/assets/de75b6cb-2820-4cf1-9822-f8e58bd88e89)

## Ghidra setup
Resources:
* [Ghidra](https://github.com/NationalSecurityAgency/ghidra/releases) download
* JDK: ??
* Windows data types: https://github.com/0x6d696368/ghidra-data/tree/master/typeinfo

## Battery driver
[Writing Battery Miniclass Drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/battery/writing-battery-miniclass-drivers)


## Decompiled driver
```
typedef unsigned char   undefined;

typedef unsigned char    bool;
typedef unsigned char    byte;
typedef unsigned int    dword;
typedef unsigned long long    GUID;
typedef pointer32 ImageBaseOffset32;

typedef long long    longlong;
typedef unsigned long long    qword;
typedef unsigned char    uchar;
typedef unsigned int    uint;
typedef unsigned long long    ulonglong;
typedef unsigned char    undefined1;
typedef unsigned short    undefined2;
typedef unsigned int    undefined4;
typedef unsigned long long    undefined8;
typedef unsigned short    ushort;
typedef unsigned short    wchar16;
typedef unsigned short    word;
typedef struct CLIENT_ID CLIENT_ID, *PCLIENT_ID;

struct CLIENT_ID {
    void *UniqueProcess;
    void *UniqueThread;
};

typedef union IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion, *PIMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion;

typedef struct IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct, *PIMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct;

struct IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct {
    dword OffsetToDirectory;
    dword DataIsDirectory;
};

union IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion {
    dword OffsetToData;
    struct IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct;
};

typedef struct _IMAGE_RUNTIME_FUNCTION_ENTRY _IMAGE_RUNTIME_FUNCTION_ENTRY, *P_IMAGE_RUNTIME_FUNCTION_ENTRY;

struct _IMAGE_RUNTIME_FUNCTION_ENTRY {
    ImageBaseOffset32 BeginAddress;
    ImageBaseOffset32 EndAddress;
    ImageBaseOffset32 UnwindInfoAddressOrData;
};

typedef struct IMAGE_DOS_HEADER IMAGE_DOS_HEADER, *PIMAGE_DOS_HEADER;

struct IMAGE_DOS_HEADER {
    char e_magic[2]; // Magic number
    word e_cblp; // Bytes of last page
    word e_cp; // Pages in file
    word e_crlc; // Relocations
    word e_cparhdr; // Size of header in paragraphs
    word e_minalloc; // Minimum extra paragraphs needed
    word e_maxalloc; // Maximum extra paragraphs needed
    word e_ss; // Initial (relative) SS value
    word e_sp; // Initial SP value
    word e_csum; // Checksum
    word e_ip; // Initial IP value
    word e_cs; // Initial (relative) CS value
    word e_lfarlc; // File address of relocation table
    word e_ovno; // Overlay number
    word e_res[4][4]; // Reserved words
    word e_oemid; // OEM identifier (for e_oeminfo)
    word e_oeminfo; // OEM information; e_oemid specific
    word e_res2[10][10]; // Reserved words
    dword e_lfanew; // File address of new exe header
    byte e_program[64]; // Actual DOS program
};

typedef struct Var Var, *PVar;

struct Var {
    word wLength;
    word wValueLength;
    word wType;
};

typedef struct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct, *PIMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct;

struct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct {
    dword NameOffset;
    dword NameIsString;
};

typedef struct IMAGE_LOAD_CONFIG_CODE_INTEGRITY IMAGE_LOAD_CONFIG_CODE_INTEGRITY, *PIMAGE_LOAD_CONFIG_CODE_INTEGRITY;

struct IMAGE_LOAD_CONFIG_CODE_INTEGRITY {
    word Flags;
    word Catalog;
    dword CatalogOffset;
    dword Reserved;
};

typedef struct IMAGE_DEBUG_DIRECTORY IMAGE_DEBUG_DIRECTORY, *PIMAGE_DEBUG_DIRECTORY;

struct IMAGE_DEBUG_DIRECTORY {
    dword Characteristics;
    dword TimeDateStamp;
    word MajorVersion;
    word MinorVersion;
    dword Type;
    dword SizeOfData;
    dword AddressOfRawData;
    dword PointerToRawData;
};

typedef struct IMAGE_FILE_HEADER IMAGE_FILE_HEADER, *PIMAGE_FILE_HEADER;

struct IMAGE_FILE_HEADER {
    word Machine; // 34404
    word NumberOfSections;
    dword TimeDateStamp;
    dword PointerToSymbolTable;
    dword NumberOfSymbols;
    word SizeOfOptionalHeader;
    word Characteristics;
};

typedef struct IMAGE_LOAD_CONFIG_DIRECTORY64 IMAGE_LOAD_CONFIG_DIRECTORY64, *PIMAGE_LOAD_CONFIG_DIRECTORY64;

typedef enum IMAGE_GUARD_FLAGS {
    IMAGE_GUARD_CF_INSTRUMENTED=256,
    IMAGE_GUARD_CFW_INSTRUMENTED=512,
    IMAGE_GUARD_CF_FUNCTION_TABLE_PRESENT=1024,
    IMAGE_GUARD_SECURITY_COOKIE_UNUSED=2048,
    IMAGE_GUARD_PROTECT_DELAYLOAD_IAT=4096,
    IMAGE_GUARD_DELAYLOAD_IAT_IN_ITS_OWN_SECTION=8192,
    IMAGE_GUARD_CF_EXPORT_SUPPRESSION_INFO_PRESENT=16384,
    IMAGE_GUARD_CF_ENABLE_EXPORT_SUPPRESSION=32768,
    IMAGE_GUARD_CF_LONGJUMP_TABLE_PRESENT=65536,
    IMAGE_GUARD_RF_INSTRUMENTED=131072,
    IMAGE_GUARD_RF_ENABLE=262144,
    IMAGE_GUARD_RF_STRICT=524288,
    IMAGE_GUARD_CF_FUNCTION_TABLE_SIZE_MASK_1=268435456,
    IMAGE_GUARD_CF_FUNCTION_TABLE_SIZE_MASK_2=536870912,
    IMAGE_GUARD_CF_FUNCTION_TABLE_SIZE_MASK_4=1073741824,
    IMAGE_GUARD_CF_FUNCTION_TABLE_SIZE_MASK_8=2147483648
} IMAGE_GUARD_FLAGS;

struct IMAGE_LOAD_CONFIG_DIRECTORY64 {
    dword Size;
    dword TimeDateStamp;
    word MajorVersion;
    word MinorVersion;
    dword GlobalFlagsClear;
    dword GlobalFlagsSet;
    dword CriticalSectionDefaultTimeout;
    qword DeCommitFreeBlockThreshold;
    qword DeCommitTotalFreeThreshold;
    pointer64 LockPrefixTable;
    qword MaximumAllocationSize;
    qword VirtualMemoryThreshold;
    qword ProcessAffinityMask;
    dword ProcessHeapFlags;
    word CsdVersion;
    word DependentLoadFlags;
    pointer64 EditList;
    pointer64 SecurityCookie;
    pointer64 SEHandlerTable;
    qword SEHandlerCount;
    pointer64 GuardCFCCheckFunctionPointer;
    pointer64 GuardCFDispatchFunctionPointer;
    pointer64 GuardCFFunctionTable;
    qword GuardCFFunctionCount;
    enum IMAGE_GUARD_FLAGS GuardFlags;
    struct IMAGE_LOAD_CONFIG_CODE_INTEGRITY CodeIntegrity;
    pointer64 GuardAddressTakenIatEntryTable;
    qword GuardAddressTakenIatEntryCount;
    pointer64 GuardLongJumpTargetTable;
    qword GuardLongJumpTargetCount;
    pointer64 DynamicValueRelocTable;
    pointer64 CHPEMetadataPointer;
    pointer64 GuardRFFailureRoutine;
    pointer64 GuardRFFailureRoutineFunctionPointer;
    dword DynamicValueRelocTableOffset;
    word DynamicValueRelocTableSection;
    word Reserved1;
    pointer64 GuardRFVerifyStackPointerFunctionPointer;
    dword HotPatchTableOffset;
    dword Reserved2;
    qword Reserved3;
};

typedef struct StringFileInfo StringFileInfo, *PStringFileInfo;

struct StringFileInfo {
    word wLength;
    word wValueLength;
    word wType;
};

typedef union IMAGE_RESOURCE_DIRECTORY_ENTRY IMAGE_RESOURCE_DIRECTORY_ENTRY, *PIMAGE_RESOURCE_DIRECTORY_ENTRY;

typedef union IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion, *PIMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion;

union IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion {
    struct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct;
    dword Name;
    word Id;
};

union IMAGE_RESOURCE_DIRECTORY_ENTRY {
    union IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion NameUnion;
    union IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion DirectoryUnion;
};

typedef struct IMAGE_OPTIONAL_HEADER64 IMAGE_OPTIONAL_HEADER64, *PIMAGE_OPTIONAL_HEADER64;

typedef struct IMAGE_DATA_DIRECTORY IMAGE_DATA_DIRECTORY, *PIMAGE_DATA_DIRECTORY;

struct IMAGE_DATA_DIRECTORY {
    ImageBaseOffset32 VirtualAddress;
    dword Size;
};

struct IMAGE_OPTIONAL_HEADER64 {
    word Magic;
    byte MajorLinkerVersion;
    byte MinorLinkerVersion;
    dword SizeOfCode;
    dword SizeOfInitializedData;
    dword SizeOfUninitializedData;
    ImageBaseOffset32 AddressOfEntryPoint;
    ImageBaseOffset32 BaseOfCode;
    pointer64 ImageBase;
    dword SectionAlignment;
    dword FileAlignment;
    word MajorOperatingSystemVersion;
    word MinorOperatingSystemVersion;
    word MajorImageVersion;
    word MinorImageVersion;
    word MajorSubsystemVersion;
    word MinorSubsystemVersion;
    dword Win32VersionValue;
    dword SizeOfImage;
    dword SizeOfHeaders;
    dword CheckSum;
    word Subsystem;
    word DllCharacteristics;
    qword SizeOfStackReserve;
    qword SizeOfStackCommit;
    qword SizeOfHeapReserve;
    qword SizeOfHeapCommit;
    dword LoaderFlags;
    dword NumberOfRvaAndSizes;
    struct IMAGE_DATA_DIRECTORY DataDirectory[16];
};

typedef struct StringTable StringTable, *PStringTable;

struct StringTable {
    word wLength;
    word wValueLength;
    word wType;
};

typedef struct IMAGE_SECTION_HEADER IMAGE_SECTION_HEADER, *PIMAGE_SECTION_HEADER;

typedef union Misc Misc, *PMisc;

typedef enum SectionFlags {
    IMAGE_SCN_TYPE_NO_PAD=8,
    IMAGE_SCN_RESERVED_0001=16,
    IMAGE_SCN_CNT_CODE=32,
    IMAGE_SCN_CNT_INITIALIZED_DATA=64,
    IMAGE_SCN_CNT_UNINITIALIZED_DATA=128,
    IMAGE_SCN_LNK_OTHER=256,
    IMAGE_SCN_LNK_INFO=512,
    IMAGE_SCN_RESERVED_0040=1024,
    IMAGE_SCN_LNK_REMOVE=2048,
    IMAGE_SCN_LNK_COMDAT=4096,
    IMAGE_SCN_GPREL=32768,
    IMAGE_SCN_MEM_16BIT=131072,
    IMAGE_SCN_MEM_PURGEABLE=131072,
    IMAGE_SCN_MEM_LOCKED=262144,
    IMAGE_SCN_MEM_PRELOAD=524288,
    IMAGE_SCN_ALIGN_1BYTES=1048576,
    IMAGE_SCN_ALIGN_2BYTES=2097152,
    IMAGE_SCN_ALIGN_4BYTES=3145728,
    IMAGE_SCN_ALIGN_8BYTES=4194304,
    IMAGE_SCN_ALIGN_16BYTES=5242880,
    IMAGE_SCN_ALIGN_32BYTES=6291456,
    IMAGE_SCN_ALIGN_64BYTES=7340032,
    IMAGE_SCN_ALIGN_128BYTES=8388608,
    IMAGE_SCN_ALIGN_256BYTES=9437184,
    IMAGE_SCN_ALIGN_512BYTES=10485760,
    IMAGE_SCN_ALIGN_1024BYTES=11534336,
    IMAGE_SCN_ALIGN_2048BYTES=12582912,
    IMAGE_SCN_ALIGN_4096BYTES=13631488,
    IMAGE_SCN_ALIGN_8192BYTES=14680064,
    IMAGE_SCN_LNK_NRELOC_OVFL=16777216,
    IMAGE_SCN_MEM_DISCARDABLE=33554432,
    IMAGE_SCN_MEM_NOT_CACHED=67108864,
    IMAGE_SCN_MEM_NOT_PAGED=134217728,
    IMAGE_SCN_MEM_SHARED=268435456,
    IMAGE_SCN_MEM_EXECUTE=536870912,
    IMAGE_SCN_MEM_READ=1073741824,
    IMAGE_SCN_MEM_WRITE=2147483648
} SectionFlags;

union Misc {
    dword PhysicalAddress;
    dword VirtualSize;
};

struct IMAGE_SECTION_HEADER {
    char Name[8];
    union Misc Misc;
    ImageBaseOffset32 VirtualAddress;
    dword SizeOfRawData;
    dword PointerToRawData;
    dword PointerToRelocations;
    dword PointerToLinenumbers;
    word NumberOfRelocations;
    word NumberOfLinenumbers;
    enum SectionFlags Characteristics;
};

typedef struct IMAGE_NT_HEADERS64 IMAGE_NT_HEADERS64, *PIMAGE_NT_HEADERS64;

struct IMAGE_NT_HEADERS64 {
    char Signature[4];
    struct IMAGE_FILE_HEADER FileHeader;
    struct IMAGE_OPTIONAL_HEADER64 OptionalHeader;
};

typedef struct VS_VERSION_INFO VS_VERSION_INFO, *PVS_VERSION_INFO;

struct VS_VERSION_INFO {
    word StructLength;
    word ValueLength;
    word StructType;
    wchar16 Info[16];
    byte Padding[2];
    dword Signature;
    word StructVersion[2];
    word FileVersion[4];
    word ProductVersion[4];
    dword FileFlagsMask[2];
    dword FileFlags;
    dword FileOS;
    dword FileType;
    dword FileSubtype;
    dword FileTimestamp;
};

typedef struct IMAGE_RESOURCE_DIR_STRING_U_6 IMAGE_RESOURCE_DIR_STRING_U_6, *PIMAGE_RESOURCE_DIR_STRING_U_6;

struct IMAGE_RESOURCE_DIR_STRING_U_6 {
    word Length;
    wchar16 NameString[3];
};

typedef struct IMAGE_RESOURCE_DATA_ENTRY IMAGE_RESOURCE_DATA_ENTRY, *PIMAGE_RESOURCE_DATA_ENTRY;

struct IMAGE_RESOURCE_DATA_ENTRY {
    dword OffsetToData;
    dword Size;
    dword CodePage;
    dword Reserved;
};

typedef struct VarFileInfo VarFileInfo, *PVarFileInfo;

struct VarFileInfo {
    word wLength;
    word wValueLength;
    word wType;
};

typedef struct IMAGE_RESOURCE_DIRECTORY IMAGE_RESOURCE_DIRECTORY, *PIMAGE_RESOURCE_DIRECTORY;

struct IMAGE_RESOURCE_DIRECTORY {
    dword Characteristics;
    dword TimeDateStamp;
    word MajorVersion;
    word MinorVersion;
    word NumberOfNamedEntries;
    word NumberOfIdEntries;
};

typedef struct StringInfo StringInfo, *PStringInfo;

struct StringInfo {
    word wLength;
    word wValueLength;
    word wType;
};

typedef struct GuardCfgTableEntry GuardCfgTableEntry, *PGuardCfgTableEntry;

struct GuardCfgTableEntry {
    ImageBaseOffset32 Offset;
};

typedef ulonglong size_t;

typedef struct DotNetPdbInfo DotNetPdbInfo, *PDotNetPdbInfo;

struct DotNetPdbInfo {
    char signature[4];
    GUID guid;
    dword age;
    char pdbpath[11];
};




undefined FUN_1c0001008(longlong param_1)

{
  int *piVar1;
  int iVar2;
  undefined uVar3;
  
  uVar3 = 0;
  LOCK();
  *(int *)(param_1 + 0x158) = *(int *)(param_1 + 0x158) + 1;
  UNLOCK();
  if (*(char *)(param_1 + 0x178) == '\0') {
    uVar3 = 1;
  }
  else {
    LOCK();
    piVar1 = (int *)(param_1 + 0x158);
    iVar2 = *piVar1;
    *piVar1 = *piVar1 + -1;
    UNLOCK();
    if (iVar2 == 1) {
      KeSetEvent(param_1 + 0x160,0,0);
    }
  }
  return uVar3;
}



void FUN_1c0001060(longlong param_1)

{
  int *piVar1;
  int iVar2;
  
  LOCK();
  piVar1 = (int *)(param_1 + 0x158);
  iVar2 = *piVar1;
  *piVar1 = *piVar1 + -1;
  UNLOCK();
  if (iVar2 == 1) {
    KeSetEvent(param_1 + 0x160,0,0);
  }
  return;
}



undefined8 FUN_1c00010a0(undefined8 param_1,undefined8 param_2)

{
  undefined4 *puVar1;
  undefined8 uVar2;
  longlong lVar3;
  longlong local_res18 [2];
  
  local_res18[0] = 0;
  uVar2 = IoCreateDevice(param_1,0x1a0,0,0x29,0x100,0,local_res18);
  if ((int)uVar2 == 0) {
    lVar3 = IoAttachDeviceToDeviceStack(local_res18[0]);
    if (lVar3 == 0) {
      IoDeleteDevice(local_res18[0]);
      uVar2 = 0xc0000001;
    }
    else {
      puVar1 = *(undefined4 **)(local_res18[0] + 0x40);
      *puVar1 = 0xc80000;
      memset(puVar1 + 4,0,200);
      *(undefined4 **)(puVar1 + 2) = puVar1 + 4;
      *(undefined8 *)(puVar1 + 0x3e) = 0;
      *(uint *)(local_res18[0] + 0x30) = *(uint *)(local_res18[0] + 0x30) | 0x2004;
      *(uint *)(local_res18[0] + 0x30) = *(uint *)(local_res18[0] + 0x30) & 0xffffff7f;
      *(undefined8 *)(puVar1 + 0x36) = param_2;
      puVar1[0x42] = 0xffffffff;
      *(longlong *)(puVar1 + 0x38) = local_res18[0];
      *(longlong *)(puVar1 + 0x3a) = lVar3;
      puVar1[0x46] = 2;
      *(undefined2 *)((longlong)puVar1 + 0x105) = 1;
      *(undefined *)((longlong)puVar1 + 0x107) = 0;
      IoInitializeRemoveLockEx(puVar1 + 0x4c,0x48746142,10,0x14,0x20);
      puVar1[0x66] = 0;
      KeInitializeEvent(puVar1 + 0x60,0,0);
      puVar1[0x56] = 1;
      *(undefined *)(puVar1 + 0x5e) = 0;
      KeInitializeEvent(puVar1 + 0x58,1,0);
      uVar2 = 0;
    }
  }
  return uVar2;
}



undefined4 FUN_1c0001240(longlong param_1,longlong param_2)

{
  longlong lVar1;
  longlong lVar2;
  int iVar3;
  undefined4 uVar4;
  
  lVar2 = *(longlong *)(param_1 + 0x40);
  lVar1 = lVar2 + 0x130;
  iVar3 = IoAcquireRemoveLockEx(lVar1,0x48746142,&LAB_1c0006120,1,0x20);
  if (iVar3 < 0) {
    uVar4 = 0xc000000e;
    *(undefined4 *)(param_2 + 0x30) = 0xc000000e;
    IofCompleteRequest(param_2,0);
  }
  else {
    *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
    *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
    uVar4 = IofCallDriver(*(undefined8 *)(lVar2 + 0xe8),param_2);
    IoReleaseRemoveLockEx(lVar1,0x48746142,0x20);
  }
  return uVar4;
}



void FUN_1c0001300(longlong param_1,longlong param_2)

{
  longlong lVar1;
  
  lVar1 = *(longlong *)(param_1 + 0x40);
  *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
  *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
  IofCallDriver(*(undefined8 *)(lVar1 + 0xe8));
  return;
}



void _guard_check_icall(void)

{
  return;
}



ulonglong FUN_1c0001350(longlong param_1,ulonglong param_2)

{
  uint *puVar1;
  longlong lVar2;
  byte bVar3;
  longlong lVar4;
  longlong lVar5;
  undefined8 *puVar6;
  bool bVar7;
  int iVar8;
  int extraout_EAX;
  int extraout_EAX_00;
  undefined8 uVar9;
  ulonglong uVar10;
  ulonglong unaff_RBX;
  uint uVar11;
  undefined4 uVar12;
  undefined local_38 [32];
  
  lVar4 = *(longlong *)(param_1 + 0x40);
  lVar5 = *(longlong *)(param_2 + 0xb8);
  uVar10 = 0x48746142;
  lVar2 = lVar4 + 0x130;
  bVar7 = false;
  iVar8 = -0x3fffff45;
  IoAcquireRemoveLockEx(lVar2,0x48746142,&LAB_1c0006120,1,0x20);
  bVar3 = *(byte *)(lVar5 + 1);
  uVar12 = (undefined4)(param_2 >> 0x20);
  if (bVar3 < 6) {
    if (bVar3 == 5) {
LAB_1c0001433:
      iVar8 = 0;
LAB_1c00015cd:
      *(int *)(param_2 + 0x30) = iVar8;
LAB_1c00015d0:
      if (-1 < iVar8) goto LAB_1c00015ef;
    }
    else {
      if (bVar3 == 0) {
        if (*(char *)(lVar4 + 0x105) == '\0') {
LAB_1c000144e:
          KeInitializeEvent(local_38,1);
          puVar6 = *(undefined8 **)(param_2 + 0xb8);
          puVar6[-9] = *puVar6;
          puVar6[-8] = puVar6[1];
          puVar6[-7] = puVar6[2];
          puVar6[-6] = puVar6[3];
          *(undefined4 *)(puVar6 + -5) = *(undefined4 *)(puVar6 + 4);
          *(undefined4 *)((longlong)puVar6 + -0x24) = *(undefined4 *)((longlong)puVar6 + 0x24);
          *(undefined4 *)(puVar6 + -4) = *(undefined4 *)(puVar6 + 5);
          *(undefined4 *)((longlong)puVar6 + -0x1c) = *(undefined4 *)((longlong)puVar6 + 0x2c);
          puVar6[-3] = puVar6[6];
          *(undefined *)((longlong)puVar6 + -0x45) = 0;
          lVar5 = *(longlong *)(param_2 + 0xb8);
          *(code **)(lVar5 + -0x10) = FUN_1c0002320;
          *(undefined **)(lVar5 + -8) = local_38;
          *(undefined *)(lVar5 + -0x45) = 0xe0;
          *(undefined4 *)(param_2 + 0x30) = 0;
          uVar10 = param_2;
          iVar8 = IofCallDriver(*(undefined8 *)(lVar4 + 0xe8));
          if (iVar8 == 0x103) {
            uVar10 = 0;
            KeWaitForSingleObject(local_38,0,0,0,0);
            iVar8 = *(int *)(param_2 + 0x30);
          }
          if (-1 < iVar8) {
            uVar11 = FUN_1c00045b0(param_1,uVar10);
            param_2 = CONCAT44(uVar12,uVar11);
            if (-1 < extraout_EAX) goto LAB_1c000151e;
          }
          *(undefined *)(lVar4 + 0x107) = 1;
          IoInvalidateDeviceState(*(undefined8 *)(lVar4 + 0xd8));
LAB_1c000151e:
          *(undefined4 *)(param_2 + 0x30) = 0;
          IofCompleteRequest(param_2,0);
          IoReleaseRemoveLockEx(lVar2,0x48746142,0x20);
          return unaff_RBX;
        }
        *(undefined2 *)(lVar4 + 0x105) = 0x100;
        goto LAB_1c0001433;
      }
      if (bVar3 == 1) {
LAB_1c000156c:
        FUN_1c0004bc4(param_1);
        goto LAB_1c0001433;
      }
      if (bVar3 == 2) {
        IoReleaseRemoveLockAndWaitEx(lVar2,0x48746142,0x20);
        bVar7 = true;
        IoDetachDevice(*(undefined8 *)(lVar4 + 0xe8));
        IoDeleteDevice(param_1);
        goto LAB_1c0001433;
      }
      if (bVar3 == 3) goto LAB_1c000144e;
      if (bVar3 == 4) {
        uVar9 = FUN_1c0004bc4(param_1);
        iVar8 = (int)uVar9;
        goto LAB_1c00015c5;
      }
    }
    if (iVar8 != -0x3fffff45) {
      IofCompleteRequest(param_2,0);
      goto LAB_1c0001612;
    }
  }
  else {
    if (bVar3 == 6) {
      iVar8 = 0;
LAB_1c00015c5:
      if (iVar8 != -0x3fffff45) goto LAB_1c00015cd;
      goto LAB_1c00015d0;
    }
    if (bVar3 == 9) {
      puVar1 = (uint *)(*(longlong *)(lVar5 + 8) + 4);
      *puVar1 = *puVar1 | 0x210;
      goto LAB_1c0001433;
    }
    if (bVar3 == 0x14) {
      if (*(char *)(lVar4 + 0x106) == '\x01') {
        *(undefined *)(lVar4 + 0x106) = 0;
        uVar11 = FUN_1c00045b0(param_1,uVar10);
        param_2 = CONCAT44(uVar12,uVar11);
        if (extraout_EAX_00 < 0) {
          *(undefined *)(lVar4 + 0x107) = 1;
        }
      }
      if (*(char *)(lVar4 + 0x107) != '\0') {
        *(ulonglong *)(param_2 + 0x38) = *(ulonglong *)(param_2 + 0x38) | 4;
      }
      goto LAB_1c0001433;
    }
    if (bVar3 == 0x17) goto LAB_1c000156c;
  }
LAB_1c00015ef:
  *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
  *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
  IofCallDriver(*(undefined8 *)(lVar4 + 0xe8),param_2);
LAB_1c0001612:
  if (!bVar7) {
    IoReleaseRemoveLockEx(lVar2,0x48746142,0x20);
  }
  return unaff_RBX;
}



void FUN_1c0001660(longlong param_1,longlong param_2)

{
  longlong lVar1;
  longlong lVar2;
  char cVar3;
  
  *(undefined8 *)(param_2 + 0x38) = 0;
  lVar1 = *(longlong *)(param_2 + 0xb8);
  lVar2 = *(longlong *)(param_1 + 0x40);
  if ((((*(char *)(lVar1 + 1) == '\x02') && (*(int *)(lVar1 + 0x10) == 0)) &&
      (5 < *(int *)(lVar1 + 0x18))) && (*(longlong *)(lVar2 + 0xf8) != 0)) {
    cVar3 = FUN_1c0001008(lVar2);
    if (cVar3 != '\0') {
      FUN_1c0005734(*(longlong *)(lVar2 + 0xf8),0xc,(undefined4 *)(lVar2 + 0x108),'\x01');
      FUN_1c0001060(lVar2);
    }
  }
  PoStartNextPowerIrp(param_2);
  *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
  *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
  PoCallDriver(*(undefined8 *)(lVar2 + 0xe8),param_2);
  return;
}



undefined8 FUN_1c0001710(void)

{
  return 0xc0000001;
}



void FUN_1c0001720(undefined8 param_1)

{
  ExAllocatePoolWithTag(0x200,param_1,0x48746142);
  return;
}



ushort * FUN_1c000174c(ushort *param_1,undefined8 *param_2)

{
  ushort uVar1;
  longlong lVar2;
  void *_Dst;
  
  *(undefined *)(param_1 + 10) = 1;
  param_1[8] = 0;
  param_1[9] = 0;
  lVar2 = -1;
  do {
    lVar2 = lVar2 + 1;
  } while (*(short *)((longlong)param_2 + lVar2 * 2) != 0);
  uVar1 = (short)lVar2 * 2;
  *param_1 = uVar1;
  uVar1 = uVar1 + 2;
  param_1[1] = uVar1;
  _Dst = (void *)ExAllocatePoolWithTag(1,uVar1,0x48746142);
  *(void **)(param_1 + 4) = _Dst;
  if (_Dst == (void *)0x0) {
    param_1[8] = 0x9a;
    param_1[9] = 0xc000;
  }
  else {
    memset(_Dst,0,(ulonglong)param_1[1]);
    FUN_1c0005a40(*(undefined8 **)(param_1 + 4),param_2,(ulonglong)*param_1);
  }
  return param_1;
}



void FUN_1c00017ec(short *param_1,short *param_2)

{
  undefined4 uVar1;
  ushort uVar2;
  undefined8 local_18;
  void *pvStack_10;
  
  uVar2 = *param_2 + *param_1 + 2;
  pvStack_10 = (void *)0x0;
  local_18 = (ulonglong)uVar2 << 0x10;
  pvStack_10 = (void *)ExAllocatePoolWithTag(1,uVar2,0x48746142);
  if (pvStack_10 == (void *)0x0) {
    uVar1 = 0xc000009a;
  }
  else {
    memset(pvStack_10,0,local_18 >> 0x10 & 0xffff);
    RtlCopyUnicodeString(&local_18,param_1);
    uVar1 = RtlAppendUnicodeStringToString(&local_18,param_2);
    if ((*(char *)(param_1 + 10) == '\x01') && (*(longlong *)(param_1 + 4) != 0)) {
      ExFreePoolWithTag(*(longlong *)(param_1 + 4),0);
    }
    *param_1 = (short)local_18;
    *(void **)(param_1 + 4) = pvStack_10;
    param_1[1] = local_18._2_2_;
    *(undefined *)(param_1 + 10) = 1;
  }
  *(undefined4 *)(param_1 + 8) = uVar1;
  return;
}



undefined8 FUN_1c00018e0(ushort *param_1,undefined8 *param_2)

{
  char *pcVar1;
  undefined8 uVar2;
  char *pcVar3;
  
  pcVar1 = (char *)ExAllocatePoolWithTag(1,(*param_1 >> 1) + 1,0x48746142);
  *param_2 = pcVar1;
  if (pcVar1 == (char *)0x0) {
    uVar2 = 0xc0000001;
  }
  else {
    for (pcVar3 = *(char **)(param_1 + 4); *pcVar3 != '\0'; pcVar3 = pcVar3 + 2) {
      *pcVar1 = *pcVar3;
      pcVar1 = pcVar1 + 1;
    }
    *pcVar1 = '\0';
    uVar2 = 0;
  }
  return uVar2;
}



int FUN_1c0001950(longlong param_1,longlong param_2)

{
  int iVar1;
  longlong lVar2;
  longlong lVar3;
  char cVar4;
  int iVar5;
  int iVar6;
  bool bVar7;
  undefined8 local_res8;
  
  lVar2 = *(longlong *)(param_1 + 0x40);
  iVar6 = -0x3fffff45;
  iVar5 = *(int *)(lVar2 + 0x198);
  do {
    LOCK();
    iVar1 = *(int *)(lVar2 + 0x198);
    bVar7 = iVar5 == iVar1;
    if (bVar7) {
      *(int *)(lVar2 + 0x198) = iVar5;
      iVar1 = iVar5;
    }
    iVar5 = iVar1;
    UNLOCK();
  } while (!bVar7);
  if (iVar5 == 0) {
    local_res8 = 0xffffffffff676980;
    KeWaitForSingleObject(lVar2 + 0x180,0,0,0,&local_res8);
  }
  cVar4 = FUN_1c0001008(lVar2);
  if (cVar4 == '\0') {
    iVar6 = -0x3ffffd4a;
    *(undefined4 *)(param_2 + 0x30) = 0xc00002b6;
    IofCompleteRequest(param_2,0);
  }
  else {
    if ((*(longlong **)(lVar2 + 0xf8) != (longlong *)0x0) &&
       (lVar3 = **(longlong **)(lVar2 + 0xf8), lVar3 != 0)) {
      iVar6 = BatteryClassIoctl(lVar3,param_2);
    }
    FUN_1c0001060(lVar2);
  }
  if (iVar6 == -0x3fffff45) {
    *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
    *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
    iVar6 = IofCallDriver(*(undefined8 *)(lVar2 + 0xe8),param_2);
  }
  return iVar6;
}



void FUN_1c0001a50(longlong param_1,longlong *param_2)

{
  ushort uVar1;
  char cVar2;
  uint local_res8 [2];
  
  local_res8[0] = 0xffffffff;
  uVar1 = *(ushort *)(*param_2 + 0x14);
  if (uVar1 != 0x42) {
    if (uVar1 < 0x44) {
      return;
    }
    if (0x45 < uVar1) {
      if (uVar1 == 0x66) {
        cVar2 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0xc,local_res8,'\0');
        if ((((cVar2 != '\0') && (local_res8[0] != 0xffffffff)) &&
            (*(uint *)(param_2 + 4) != 0xffffffff)) && (local_res8[0] < *(uint *)(param_2 + 4))) {
          return;
        }
      }
      else if ((uVar1 != 0x69) && (uVar1 != 0xd0)) {
        return;
      }
    }
  }
  *(undefined *)(*(longlong *)(param_1 + 0xf8) + 0x10) = 0;
  cVar2 = FUN_1c0001008(param_1);
  if (cVar2 != '\0') {
    BatteryClassStatusNotify(**(undefined8 **)(param_1 + 0xf8));
    FUN_1c0001060(param_1);
  }
  return;
}



undefined8 FUN_1c0001b20(longlong param_1,uint *param_2)

{
  char cVar1;
  undefined8 uVar2;
  
  cVar1 = FUN_1c0001008(param_1);
  if (cVar1 == '\0') {
    uVar2 = 0xc000000e;
  }
  else {
    *param_2 = (uint)*(ushort *)(*(longlong *)(param_1 + 0xf8) + 0x60);
    FUN_1c0001060(param_1);
    uVar2 = 0;
  }
  return uVar2;
}



uint FUN_1c0001b70(longlong param_1,uint param_2,longlong param_3)

{
  longlong lVar1;
  uint uVar2;
  char cVar3;
  undefined8 *puVar4;
  longlong *plVar5;
  ulonglong uVar6;
  short sVar7;
  int local_res8 [2];
  
  lVar1 = *(longlong *)(param_1 + 0xf8);
  cVar3 = FUN_1c0001008(param_1);
  if (cVar3 != '\0') {
    if (*(ushort *)(lVar1 + 0x60) == param_2) {
      if ((*(int *)(param_3 + 8) != -1) &&
         (local_res8[0] = *(int *)(param_3 + 4), local_res8[0] != -1)) {
        if (*(char *)(lVar1 + 0x11) == '\0') {
          if (local_res8[0] == 0) {
            local_res8[0] = 0;
          }
          else {
            puVar4 = (undefined8 *)FUN_1c00055b4(lVar1,0x11);
            if ((puVar4 == (undefined8 *)0x0) || (*(int *)*puVar4 == 0)) {
              local_res8[0] = *(int *)(param_3 + 4);
            }
            else {
              plVar5 = (longlong *)FUN_1c00055b4(lVar1,0x11);
              if (plVar5 == (longlong *)0x0) {
                sVar7 = 0;
              }
              else {
                sVar7 = *(short *)(*plVar5 + 4);
              }
              uVar2 = *(uint *)(lVar1 + 0x28);
              if (*(uint *)(lVar1 + 0x28) == 0) {
                uVar2 = 24000;
              }
              uVar6 = FUN_1c0004068((uint)((*(int *)(param_3 + 4) / 36000) * 1000) / uVar2,-2,sVar7)
              ;
              local_res8[0] = (int)uVar6;
            }
          }
        }
        cVar3 = FUN_1c0005734(lVar1,0xc,local_res8,'\x01');
        FUN_1c0001060(param_1);
        return ~-(uint)(cVar3 != '\0') & 0xc0000001;
      }
      FUN_1c0001060(param_1);
      return 0xc00000bb;
    }
    FUN_1c0001060(param_1);
  }
  return 0xc000000e;
}



undefined8 FUN_1c0001cc0(longlong param_1)

{
  *(undefined8 *)(*(longlong *)(param_1 + 0xf8) + 0x58) = 0;
  return 0;
}



ulonglong FUN_1c0001ce0(longlong param_1,int param_2,undefined8 *param_3)

{
  undefined8 uVar1;
  char cVar2;
  ulonglong uVar3;
  ulonglong uVar4;
  
  cVar2 = FUN_1c0001008(param_1);
  if (cVar2 == '\0') {
    return 0xc000000e;
  }
  if ((param_2 != 0) && (*(short *)(*(longlong *)(param_1 + 0xf8) + 0x60) != 0)) {
    *param_3 = 0;
    param_3[1] = 0;
    uVar3 = FUN_1c00051f4(*(longlong *)(param_1 + 0xf8));
    uVar4 = uVar3 & 0xffffffff;
    if (-1 < (int)uVar3) {
      uVar1 = *(undefined8 *)(*(longlong *)(param_1 + 0xf8) + 0x28);
      *param_3 = *(undefined8 *)(*(longlong *)(param_1 + 0xf8) + 0x20);
      param_3[1] = uVar1;
      goto LAB_1c0001d4d;
    }
  }
  uVar4 = 0xc000000e;
LAB_1c0001d4d:
  FUN_1c0001060(param_1);
  return uVar4;
}



int FUN_1c0001d80(longlong param_1,uint param_2,int param_3,undefined8 param_4,undefined8 *param_5,
                 uint param_6,uint *param_7)

{
  longlong lVar1;
  short *psVar2;
  char cVar3;
  uint *puVar4;
  ushort *puVar5;
  uint *puVar6;
  longlong *plVar7;
  ulonglong uVar8;
  short sVar9;
  int iVar10;
  int iVar11;
  short sVar12;
  uint uVar13;
  uint local_res8 [2];
  uint local_58;
  uint local_54;
  uint local_50;
  uint local_4c;
  uint local_48 [2];
  uint *local_40;
  undefined4 local_38;
  char local_34;
  
  puVar6 = (uint *)0x0;
  uVar13 = 0;
  local_res8[0] = 0;
  cVar3 = FUN_1c0001008(param_1);
  if (cVar3 == '\0') {
    return -0x3ffffff2;
  }
  if (param_2 == 0) {
LAB_1c00022e7:
    FUN_1c0001060(param_1);
    return -0x3ffffff2;
  }
  lVar1 = *(longlong *)(param_1 + 0xf8);
  if ((*(ushort *)(lVar1 + 0x60) == 0) || (param_2 != *(ushort *)(lVar1 + 0x60)))
  goto LAB_1c00022e7;
  local_48[0] = 0;
  local_40 = (uint *)0x0;
  local_34 = '\0';
  iVar11 = 0;
  iVar10 = 0;
  local_38 = 0;
  if (param_3 == 0) {
    puVar6 = (uint *)(lVar1 + 0x30);
    uVar13 = 0x24;
    iVar11 = iVar10;
    goto LAB_1c0002295;
  }
  sVar12 = 0;
  if (param_3 == 1) {
    cVar3 = FUN_1c0005734(lVar1,0x18,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar7 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x18);
      sVar9 = sVar12;
      if (plVar7 != (longlong *)0x0) {
        sVar9 = *(short *)(*plVar7 + 4);
      }
      uVar8 = FUN_1c0004068(local_res8[0],sVar9,-2);
      local_res8[0] =
           (uint)((int)((uVar8 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    local_58 = -(uint)(cVar3 != '\0') & local_res8[0];
    cVar3 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0x19,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar7 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x19);
      sVar9 = sVar12;
      if (plVar7 != (longlong *)0x0) {
        sVar9 = *(short *)(*plVar7 + 4);
      }
      uVar8 = FUN_1c0004068(local_res8[0],sVar9,-2);
      local_res8[0] =
           (uint)((int)((uVar8 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    local_50 = -(uint)(cVar3 != '\0') & local_res8[0];
    cVar3 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0x17,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar7 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x17);
      sVar9 = sVar12;
      if (plVar7 != (longlong *)0x0) {
        sVar9 = *(short *)(*plVar7 + 4);
      }
      uVar8 = FUN_1c0004068(local_res8[0],sVar9,-2);
      local_res8[0] =
           (uint)((int)((uVar8 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    local_54 = -(uint)(cVar3 != '\0') & local_res8[0];
    cVar3 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0x14,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar7 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x14);
      if (plVar7 != (longlong *)0x0) {
        sVar12 = *(short *)(*plVar7 + 4);
      }
      uVar8 = FUN_1c0004068(local_res8[0],sVar12,-2);
      local_res8[0] =
           (uint)((int)((uVar8 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    puVar6 = &local_58;
    uVar13 = 0x10;
    local_4c = -(uint)(cVar3 != '\0') & local_res8[0];
    iVar11 = iVar10;
    goto LAB_1c0002295;
  }
  if (param_3 != 2) {
    if (param_3 != 3) {
      if (param_3 == 4) {
        puVar5 = *(ushort **)(lVar1 + 0x78);
      }
      else {
        if (param_3 == 5) {
          if (*(char *)(lVar1 + 0x88) != '\0') {
            puVar6 = (uint *)(lVar1 + 0x88);
            goto LAB_1c0002060;
          }
          goto LAB_1c000206a;
        }
        if (param_3 == 6) {
          puVar5 = *(ushort **)(lVar1 + 0x80);
        }
        else {
          if (param_3 == 7) {
            if (*(short **)(lVar1 + 0x68) == (short *)0x0) {
              puVar5 = (ushort *)FUN_1c0001720(0x18);
              puVar4 = puVar6;
              if (puVar5 != (ushort *)0x0) {
                puVar4 = (uint *)FUN_1c000174c(puVar5,(undefined8 *)L"1000");
              }
              if (puVar4 == (uint *)0x0) {
                iVar11 = -0x3fffff66;
              }
              else {
                FUN_1c00017ec((short *)local_48,(short *)puVar4);
                if ((*(char *)(puVar4 + 5) == '\x01') && (*(longlong *)(puVar4 + 2) != 0)) {
                  ExFreePoolWithTag(*(longlong *)(puVar4 + 2),0);
                }
                ExFreePoolWithTag(puVar4,0);
              }
            }
            else {
              FUN_1c00017ec((short *)local_48,*(short **)(lVar1 + 0x68));
              iVar11 = 0;
            }
            psVar2 = *(short **)(*(longlong *)(param_1 + 0xf8) + 0x80);
            if (psVar2 == (short *)0x0) {
              puVar5 = (ushort *)FUN_1c0001720(0x18);
              puVar4 = puVar6;
              if (puVar5 != (ushort *)0x0) {
                puVar4 = (uint *)FUN_1c000174c(puVar5,(undefined8 *)&LAB_1c0006138);
              }
              if (puVar4 == (uint *)0x0) {
                iVar11 = -0x3fffff66;
              }
              else {
                FUN_1c00017ec((short *)local_48,(short *)puVar4);
                if ((*(char *)(puVar4 + 5) == '\x01') && (*(longlong *)(puVar4 + 2) != 0)) {
                  ExFreePoolWithTag(*(longlong *)(puVar4 + 2),0);
                }
                ExFreePoolWithTag(puVar4,0);
              }
            }
            else {
              FUN_1c00017ec((short *)local_48,psVar2);
            }
            psVar2 = *(short **)(*(longlong *)(param_1 + 0xf8) + 0x78);
            if (psVar2 == (short *)0x0) {
              puVar5 = (ushort *)FUN_1c0001720(0x18);
              if (puVar5 != (ushort *)0x0) {
                puVar6 = (uint *)FUN_1c000174c(puVar5,(undefined8 *)L"Prod");
              }
              if (puVar6 == (uint *)0x0) {
                iVar11 = -0x3fffff66;
              }
              else {
                FUN_1c00017ec((short *)local_48,(short *)puVar6);
                if ((*(char *)(puVar6 + 5) == '\x01') && (*(longlong *)(puVar6 + 2) != 0)) {
                  ExFreePoolWithTag(*(longlong *)(puVar6 + 2),0);
                }
                ExFreePoolWithTag(puVar6,0);
              }
            }
            else {
              FUN_1c00017ec((short *)local_48,psVar2);
            }
            uVar13 = local_48[0] & 0xffff;
            puVar6 = local_40;
            goto LAB_1c0002295;
          }
          if (param_3 != 8) goto LAB_1c000206a;
          puVar5 = *(ushort **)(lVar1 + 0x68);
        }
      }
      iVar11 = 0;
      if (puVar5 != (ushort *)0x0) {
        uVar13 = (uint)*puVar5;
        puVar6 = *(uint **)(puVar5 + 4);
        iVar11 = iVar10;
      }
      goto LAB_1c0002295;
    }
    cVar3 = FUN_1c0005734(lVar1,0x13,local_res8,'\0');
    if (cVar3 != '\0') {
      plVar7 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x13);
      if (plVar7 == (longlong *)0x0) {
        sVar12 = 0;
      }
      else {
        sVar12 = *(short *)(*plVar7 + 4);
      }
      uVar8 = FUN_1c0004068(local_res8[0],sVar12,0);
      local_res8[0] = (uint)uVar8;
      puVar6 = local_res8;
LAB_1c0002060:
      uVar13 = 4;
      iVar11 = iVar10;
      goto LAB_1c0002295;
    }
  }
LAB_1c000206a:
  puVar6 = (uint *)0x0;
  iVar11 = -0x3ffffff0;
LAB_1c0002295:
  *param_7 = uVar13;
  if (param_6 < uVar13) {
    iVar11 = -0x3fffffdd;
  }
  if ((-1 < iVar11) && (puVar6 != (uint *)0x0)) {
    FUN_1c0005a40(param_5,(undefined8 *)puVar6,(ulonglong)uVar13);
  }
  FUN_1c0001060(param_1);
  if (local_34 == '\x01') {
    if (local_40 != (uint *)0x0) {
      ExFreePoolWithTag(local_40,0);
      return iVar11;
    }
    return iVar11;
  }
  return iVar11;
}



undefined8 FUN_1c0002320(undefined8 param_1,undefined8 param_2,undefined8 param_3)

{
  KeSetEvent(param_3,0,0);
  return 0xc0000016;
}



ulonglong FUN_1c000234c(longlong *param_1,undefined8 param_2,short param_3,ushort param_4,
                       undefined8 *param_5)

{
  ushort uVar1;
  uint uVar2;
  undefined8 *puVar3;
  short *psVar4;
  longlong lVar5;
  longlong lVar6;
  undefined8 *puVar7;
  undefined8 *puVar8;
  undefined8 *puVar9;
  undefined8 *puVar10;
  
  lVar5 = param_1[0x210];
  puVar8 = (undefined8 *)0x0;
  uVar2 = (uint)param_4;
  puVar3 = puVar8;
  if (*(ushort *)(lVar5 + 0x3c) != 0) {
    psVar4 = (short *)(*(longlong *)(*param_1 + 0x70) + 6);
    puVar7 = puVar8;
    puVar9 = puVar8;
    do {
      if (*psVar4 == param_3) {
        if (uVar2 == (uint)puVar3) {
          puVar3 = (undefined8 *)FUN_1c0001720(0x30);
          puVar9 = puVar8;
          if (puVar3 != (undefined8 *)0x0) {
            *puVar3 = 0;
            puVar3[1] = 0;
            puVar3[2] = 0;
            *(undefined4 *)(puVar3 + 3) = 0;
            puVar3[4] = 0;
            puVar9 = puVar3;
          }
          if (puVar9 == (undefined8 *)0x0) goto LAB_1c00024ed;
          lVar5 = *(longlong *)(*param_1 + 0x70);
          *(undefined4 *)(puVar9 + 3) = 1;
          puVar9[2] = lVar5 + (longlong)(int)puVar7 * 0x48;
          *param_5 = puVar9;
          goto LAB_1c0002558;
        }
        puVar3 = (undefined8 *)(ulonglong)((uint)puVar3 + 1);
      }
      puVar7 = (undefined8 *)(ulonglong)((int)puVar7 + 1);
      puVar9 = (undefined8 *)((longlong)puVar9 + 1);
      psVar4 = psVar4 + 0x24;
    } while ((longlong)puVar9 < (longlong)(ulonglong)*(ushort *)(lVar5 + 0x3c));
  }
  if (*(ushort *)(lVar5 + 0x3a) != 0) {
    psVar4 = (short *)(*(longlong *)(*param_1 + 0x68) + 6);
    puVar7 = puVar8;
    puVar9 = puVar8;
    do {
      if (*psVar4 == param_3) {
        if (uVar2 == (uint)puVar3) {
          puVar9 = (undefined8 *)FUN_1c0001720(0x30);
          if (puVar9 != (undefined8 *)0x0) {
            *puVar9 = 0;
            puVar9[1] = 0;
            puVar9[2] = 0;
            *(undefined4 *)(puVar9 + 3) = 0;
            puVar9[4] = 0;
            puVar8 = puVar9;
          }
          if (puVar8 == (undefined8 *)0x0) goto LAB_1c00024ed;
          lVar6 = (longlong)(int)puVar7 * 9;
          lVar5 = *(longlong *)(*param_1 + 0x68);
          *(undefined4 *)(puVar8 + 3) = 2;
          goto LAB_1c00025a5;
        }
        puVar3 = (undefined8 *)(ulonglong)((uint)puVar3 + 1);
      }
      puVar7 = (undefined8 *)(ulonglong)((int)puVar7 + 1);
      puVar9 = (undefined8 *)((longlong)puVar9 + 1);
      psVar4 = psVar4 + 0x24;
    } while ((longlong)puVar9 < (longlong)(ulonglong)*(ushort *)(lVar5 + 0x3a));
  }
  if (*(ushort *)(lVar5 + 0x30) != 0) {
    psVar4 = (short *)(*(longlong *)(*param_1 + 0x20) + 6);
    puVar7 = puVar8;
    puVar9 = puVar8;
    do {
      if (*psVar4 == param_3) {
        if (uVar2 == (uint)puVar3) {
          puVar9 = (undefined8 *)FUN_1c0001720(0x30);
          if (puVar9 != (undefined8 *)0x0) {
            *puVar9 = 0;
            puVar9[1] = 0;
            puVar9[2] = 0;
            *(undefined4 *)(puVar9 + 3) = 0;
            puVar9[4] = 0;
            puVar8 = puVar9;
          }
          if (puVar8 == (undefined8 *)0x0) goto LAB_1c00024ed;
          lVar5 = *(longlong *)(*param_1 + 0x20);
          *(undefined4 *)(puVar8 + 3) = 3;
          puVar8[2] = lVar5 + (longlong)(int)puVar7 * 0x48;
          goto LAB_1c00025ad;
        }
        puVar3 = (undefined8 *)(ulonglong)((uint)puVar3 + 1);
      }
      puVar7 = (undefined8 *)(ulonglong)((int)puVar7 + 1);
      puVar9 = (undefined8 *)((longlong)puVar9 + 1);
      psVar4 = psVar4 + 0x24;
    } while ((longlong)puVar9 < (longlong)(ulonglong)*(ushort *)(lVar5 + 0x30));
  }
  if (*(ushort *)(lVar5 + 0x2e) != 0) {
    psVar4 = (short *)(*(longlong *)(*param_1 + 0x18) + 6);
    puVar7 = puVar8;
    puVar9 = puVar8;
    do {
      if (*psVar4 == param_3) {
        if (uVar2 == (uint)puVar3) {
          puVar9 = (undefined8 *)FUN_1c0001720(0x30);
          if (puVar9 != (undefined8 *)0x0) {
            *puVar9 = 0;
            puVar9[1] = 0;
            puVar9[2] = 0;
            *(undefined4 *)(puVar9 + 3) = 0;
            puVar9[4] = 0;
            puVar8 = puVar9;
          }
          if (puVar8 == (undefined8 *)0x0) goto LAB_1c00024ed;
          lVar6 = (longlong)(int)puVar7 * 9;
          lVar5 = *(longlong *)(*param_1 + 0x18);
          *(undefined4 *)(puVar8 + 3) = 4;
          goto LAB_1c00025a5;
        }
        puVar3 = (undefined8 *)(ulonglong)((uint)puVar3 + 1);
      }
      puVar7 = (undefined8 *)(ulonglong)((int)puVar7 + 1);
      puVar9 = (undefined8 *)((longlong)puVar9 + 1);
      psVar4 = psVar4 + 0x24;
    } while ((longlong)puVar9 < (longlong)(ulonglong)*(ushort *)(lVar5 + 0x2e));
  }
  if (*(ushort *)(lVar5 + 0x36) != 0) {
    psVar4 = (short *)(*(longlong *)(*param_1 + 0x48) + 6);
    puVar7 = puVar8;
    puVar9 = puVar8;
    do {
      if (*psVar4 == param_3) {
        if (uVar2 == (uint)puVar3) {
          puVar9 = (undefined8 *)FUN_1c0001720(0x30);
          if (puVar9 != (undefined8 *)0x0) {
            *puVar9 = 0;
            puVar9[1] = 0;
            puVar9[2] = 0;
            *(undefined4 *)(puVar9 + 3) = 0;
            puVar9[4] = 0;
            puVar8 = puVar9;
          }
          if (puVar8 == (undefined8 *)0x0) goto LAB_1c00024ed;
          lVar5 = *(longlong *)(*param_1 + 0x48);
          *(undefined4 *)(puVar8 + 3) = 5;
          puVar8[2] = lVar5 + (longlong)(int)puVar7 * 0x48;
          goto LAB_1c00025ad;
        }
        puVar3 = (undefined8 *)(ulonglong)((uint)puVar3 + 1);
      }
      puVar7 = (undefined8 *)(ulonglong)((int)puVar7 + 1);
      puVar9 = (undefined8 *)((longlong)puVar9 + 1);
      psVar4 = psVar4 + 0x24;
    } while ((longlong)puVar9 < (longlong)(ulonglong)*(ushort *)(lVar5 + 0x36));
  }
  uVar1 = *(ushort *)(lVar5 + 0x34);
  puVar9 = (undefined8 *)(ulonglong)uVar1;
  if (uVar1 != 0) {
    puVar9 = (undefined8 *)*param_1;
    psVar4 = (short *)(puVar9[8] + 6);
    puVar7 = puVar8;
    puVar10 = puVar8;
    do {
      if (*psVar4 == param_3) {
        if (uVar2 == (uint)puVar3) {
          puVar9 = (undefined8 *)FUN_1c0001720(0x30);
          if (puVar9 != (undefined8 *)0x0) {
            *puVar9 = 0;
            puVar9[1] = 0;
            puVar9[2] = 0;
            *(undefined4 *)(puVar9 + 3) = 0;
            puVar9[4] = 0;
            puVar8 = puVar9;
          }
          if (puVar8 != (undefined8 *)0x0) {
            lVar6 = (longlong)(int)puVar7 * 9;
            lVar5 = *(longlong *)(*param_1 + 0x40);
            *(undefined4 *)(puVar8 + 3) = 6;
LAB_1c00025a5:
            puVar8[1] = lVar5 + lVar6 * 8;
LAB_1c00025ad:
            *param_5 = puVar8;
            puVar9 = param_5;
LAB_1c0002558:
            return CONCAT71((int7)((ulonglong)puVar9 >> 8),1);
          }
          break;
        }
        puVar3 = (undefined8 *)(ulonglong)((uint)puVar3 + 1);
      }
      puVar7 = (undefined8 *)(ulonglong)((int)puVar7 + 1);
      puVar10 = (undefined8 *)((longlong)puVar10 + 1);
      psVar4 = psVar4 + 0x24;
    } while ((longlong)puVar10 < (longlong)(ulonglong)uVar1);
  }
LAB_1c00024ed:
  return (ulonglong)puVar9 & 0xffffffffffffff00;
}



void FUN_1c0002700(longlong *param_1,undefined8 param_2)

{
  undefined2 *puVar1;
  bool bVar2;
  uint uVar3;
  int iVar4;
  longlong lVar5;
  void *pvVar6;
  void *pvVar7;
  undefined8 *puVar8;
  longlong *plVar9;
  longlong *plVar10;
  longlong *plVar11;
  undefined auStackY_88 [32];
  uint local_48 [2];
  ulonglong local_40;
  undefined4 local_38;
  ulonglong local_30;
  
  local_30 = DAT_1c0007000 ^ (ulonglong)auStackY_88;
  plVar10 = (longlong *)0x0;
  local_40 = 0;
  local_38 = 0;
  param_1[0x20f] = 0;
  param_1[0x210] = 0;
  *param_1 = 0;
  param_1[5] = 0;
  bVar2 = false;
  local_48[0] = 0;
  uVar3 = FUN_1c00040b4(param_2,0xb01a8,0,0,&local_40,0xc,0);
  if ((uVar3 & 0xc0000000) != 0xc0000000) {
    lVar5 = ExAllocatePoolWithTag(0x200,local_40 & 0xffffffff);
    param_1[0x20f] = lVar5;
    if (lVar5 != 0) {
      uVar3 = FUN_1c00040b4(param_2,0xb0193,0,0,lVar5,(undefined4)local_40,0);
      if ((uVar3 & 0xc0000000) != 0xc0000000) {
        pvVar6 = (void *)ExAllocatePoolWithTag(0x200,0x40,0x48746142);
        param_1[0x210] = (longlong)pvVar6;
        if (pvVar6 != (void *)0x0) {
          memset(pvVar6,0,0x40);
          uVar3 = HidP_GetCaps(param_1[0x20f],param_1[0x210]);
          if ((uVar3 & 0xc0000000) != 0xc0000000) {
            puVar1 = (undefined2 *)param_1[0x210];
            *(undefined2 *)(param_1 + 4) = puVar1[1];
            *(undefined2 *)((longlong)param_1 + 0x22) = *puVar1;
            local_48[0] = (uint)(ushort)puVar1[0x16];
            pvVar6 = (void *)ExAllocatePoolWithTag
                                       (0x200,(ulonglong)(ushort)puVar1[0x16] * 0x18,0x48746142);
            if (pvVar6 != (void *)0x0) {
              memset(pvVar6,0,(ulonglong)local_48[0] * 0x18);
              iVar4 = HidP_GetLinkCollectionNodes(pvVar6,local_48,param_1[0x20f]);
              if (iVar4 == 0x110000) {
                pvVar7 = FUN_1c00041d4(param_1[0x20f],param_1[0x210]);
                *param_1 = (longlong)pvVar7;
                if (pvVar7 != (void *)0x0) {
                  puVar8 = (undefined8 *)FUN_1c0001720(0x10);
                  plVar9 = plVar10;
                  if (puVar8 != (undefined8 *)0x0) {
                    plVar9 = FUN_1c00031a4(puVar8,(longlong)pvVar6,(ushort)local_48[0],-1);
                  }
                  if (plVar9 != (longlong *)0x0) {
                    param_1[5] = (longlong)plVar9;
                    bVar2 = true;
                    plVar11 = plVar10;
                    if (*(short *)(plVar9 + 1) != 0) {
                      do {
                        FUN_1c00035b8(*(longlong *)((longlong)plVar11 + *plVar9),param_1);
                        uVar3 = (int)plVar10 + 1;
                        plVar10 = (longlong *)(ulonglong)uVar3;
                        plVar11 = plVar11 + 1;
                      } while ((int)uVar3 < (int)(uint)*(ushort *)(plVar9 + 1));
                    }
                  }
                }
              }
              ExFreePoolWithTag(pvVar6,0);
              if (bVar2) goto LAB_1c00029c3;
            }
          }
        }
      }
    }
  }
  if ((longlong *)param_1[5] != (longlong *)0x0) {
    FUN_1c00029f4((longlong *)param_1[5]);
    param_1[5] = 0;
  }
  if (*param_1 != 0) {
    ExFreePoolWithTag(*param_1,0);
    *param_1 = 0;
  }
  if (param_1[0x210] != 0) {
    ExFreePoolWithTag(param_1[0x210],0);
    param_1[0x210] = 0;
  }
  if (param_1[0x20f] != 0) {
    ExFreePoolWithTag(param_1[0x20f],0);
    param_1[0x20f] = 0;
  }
LAB_1c00029c3:
  FUN_1c0005910(local_30 ^ (ulonglong)auStackY_88);
  return;
}



longlong * FUN_1c00029f4(longlong *param_1)

{
  longlong lVar1;
  ushort uVar2;
  ulonglong uVar3;
  
  uVar3 = (ulonglong)*(ushort *)(param_1 + 1);
  while ((short)uVar3 != 0) {
    uVar2 = (short)uVar3 - 1;
    uVar3 = (ulonglong)uVar2;
    *(ushort *)(param_1 + 1) = uVar2;
    lVar1 = *(longlong *)(*param_1 + uVar3 * 8);
    if (lVar1 != 0) {
      FUN_1c0003398(lVar1);
      uVar3 = (ulonglong)*(ushort *)(param_1 + 1);
    }
  }
  if (*param_1 != 0) {
    ExFreePoolWithTag(*param_1,0);
  }
  ExFreePoolWithTag(param_1,0);
  return param_1;
}



void FUN_1c0002a68(longlong *param_1)

{
  longlong *plVar1;
  longlong lVar2;
  longlong lVar3;
  longlong *plVar4;
  
  lVar2 = *param_1;
  if (lVar2 != 0) {
    if (*(longlong *)(lVar2 + 0x18) != 0) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 0x18),0);
      lVar2 = *param_1;
    }
    if (*(longlong *)(lVar2 + 0x20) != 0) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 0x20),0);
      lVar2 = *param_1;
    }
    if (*(longlong *)(lVar2 + 0x40) != 0) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 0x40),0);
      lVar2 = *param_1;
    }
    if (*(longlong *)(lVar2 + 0x48) != 0) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 0x48),0);
      lVar2 = *param_1;
    }
    if (*(longlong *)(lVar2 + 0x68) != 0) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 0x68),0);
      lVar2 = *param_1;
    }
    if (*(longlong *)(lVar2 + 0x70) != 0) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 0x70),0);
      lVar2 = *param_1;
    }
    ExFreePoolWithTag(lVar2,0);
  }
  if ((longlong *)param_1[5] != (longlong *)0x0) {
    FUN_1c00029f4((longlong *)param_1[5]);
    param_1[5] = 0;
  }
  lVar3 = 0x100;
  plVar4 = param_1 + 6;
  lVar2 = 0x100;
  do {
    plVar1 = (longlong *)*plVar4;
    if (plVar1 != (longlong *)0x0) {
      if (*plVar1 != 0) {
        ExFreePoolWithTag(*plVar1,0);
        plVar1 = (longlong *)*plVar4;
      }
      ExFreePoolWithTag(plVar1);
      *plVar4 = 0;
    }
    plVar4 = plVar4 + 1;
    lVar2 = lVar2 + -1;
  } while (lVar2 != 0);
  if (param_1[0x106] != 0) {
    ExFreePoolWithTag(param_1[0x106],0);
    param_1[0x106] = 0;
  }
  plVar4 = param_1 + 0x107;
  do {
    if (*plVar4 != 0) {
      ExFreePoolWithTag(*plVar4,0);
      *plVar4 = 0;
    }
    plVar4 = plVar4 + 1;
    lVar3 = lVar3 + -1;
  } while (lVar3 != 0);
  if (param_1[0x20f] != 0) {
    ExFreePoolWithTag(param_1[0x20f],0);
  }
  if (param_1[0x210] != 0) {
    ExFreePoolWithTag(param_1[0x210],0);
  }
  return;
}



longlong FUN_1c0002c44(longlong param_1,short *param_2)

{
  longlong lVar1;
  short *psVar2;
  short *psVar3;
  longlong *plVar4;
  longlong *plVar5;
  short *psVar6;
  uint uVar7;
  short *psVar8;
  short *psVar9;
  short *psVar10;
  short *psVar11;
  
  psVar8 = (short *)0x0;
  plVar5 = *(longlong **)(param_1 + 0x28);
  psVar3 = psVar8;
  psVar2 = *(short **)(param_2 + 8);
  psVar9 = psVar8;
  psVar11 = psVar8;
  if (*(short **)(param_2 + 8) != (short *)0x0) {
    do {
      psVar6 = psVar2;
      psVar10 = psVar9;
      if (plVar5 != (longlong *)0x0) {
        for (; psVar10 = psVar9, (int)psVar11 < (int)(uint)*(ushort *)(plVar5 + 1);
            psVar11 = (short *)(ulonglong)((int)psVar11 + 1)) {
          psVar10 = *(short **)(*plVar5 + (longlong)psVar3 * 8);
          if ((psVar10[1] == *param_2) && (*psVar10 == param_2[1])) {
            plVar5 = *(longlong **)(psVar10 + 8);
            psVar3 = psVar8;
            psVar11 = psVar8;
            break;
          }
          psVar3 = (short *)((longlong)psVar3 + 1);
        }
        if (psVar3 != (short *)0x0) {
          return 0;
        }
      }
      param_2 = psVar6;
      psVar2 = *(short **)(psVar6 + 8);
      psVar9 = psVar10;
    } while (*(short **)(psVar6 + 8) != (short *)0x0);
    if (((psVar10 != (short *)0x0) &&
        (plVar5 = *(longlong **)(psVar10 + 4), plVar5 != (longlong *)0x0)) &&
       (*(ushort *)(plVar5 + 1) != 0)) {
      plVar4 = (longlong *)*plVar5;
      do {
        lVar1 = *(longlong *)*plVar4;
        if (((*(short *)(lVar1 + 0x14) == psVar6[1]) && (*(short *)(lVar1 + 0x16) == *psVar6)) &&
           (*(int *)((longlong *)*plVar4 + 3) - 1U < 4)) {
          return ((longlong *)*plVar5)[(int)psVar8];
        }
        uVar7 = (int)psVar8 + 1;
        psVar8 = (short *)(ulonglong)uVar7;
        plVar4 = plVar4 + 1;
      } while ((int)uVar7 < (int)(uint)*(ushort *)(plVar5 + 1));
    }
  }
  return 0;
}



int FUN_1c0002d30(longlong param_1)

{
  short sVar1;
  int iVar2;
  longlong lVar3;
  undefined8 local_res8;
  
  local_res8 = 0;
  if (*(longlong *)(param_1 + 0x830) == 0) {
    sVar1 = *(short *)(*(longlong *)(param_1 + 0x1080) + 4);
    if (sVar1 == 0) {
      return 0;
    }
    lVar3 = ExAllocatePoolWithTag(0x200,sVar1,0x48746142);
    *(longlong *)(param_1 + 0x830) = lVar3;
    if (lVar3 == 0) {
      return -0x3fffff66;
    }
  }
  KeInitializeEvent(param_1 + 0x1048,0,0);
  iVar2 = PsCreateSystemThread(&local_res8,0x1fffff,0,0,0,FUN_1c0002ea0,param_1);
  if (-1 < iVar2) {
    iVar2 = ObReferenceObjectByHandle(local_res8,0x1fffff,0,0,param_1 + 0x1038,0);
    if (iVar2 < 0) {
      *(undefined *)(param_1 + 0x1040) = 1;
    }
    else {
      ZwClose(local_res8);
    }
    return 0;
  }
  ExFreePoolWithTag(*(undefined8 *)(param_1 + 0x830),0);
  *(undefined8 *)(param_1 + 0x830) = 0;
  return iVar2;
}



undefined8 FUN_1c0002e70(undefined8 param_1,undefined8 param_2,longlong param_3)

{
  KeSetEvent(param_3 + 0x1048,0,0);
  return 0xc0000016;
}



void FUN_1c0002ea0(longlong param_1)

{
  longlong lVar1;
  longlong lVar2;
  longlong *plVar3;
  char cVar4;
  int iVar5;
  longlong lVar6;
  ushort uVar7;
  ulonglong uVar8;
  uint uVar9;
  ulonglong uVar10;
  ulonglong uVar11;
  ulonglong uVar12;
  
  uVar8 = 0;
  lVar1 = *(longlong *)(param_1 + 0x1090);
  cVar4 = FUN_1c0001008(lVar1);
  if (cVar4 != '\0') {
    lVar6 = IoAllocateIrp(*(undefined *)(*(longlong *)(param_1 + 0x10) + 0x4c),0);
    *(longlong *)(param_1 + 0x10a0) = lVar6;
    if ((lVar6 != 0) &&
       (lVar6 = IoAllocateMdl(*(undefined8 *)(param_1 + 0x830),
                              *(undefined2 *)(*(longlong *)(param_1 + 0x1080) + 4),0,0,0),
       lVar6 != 0)) {
      MmProbeAndLockPages(lVar6,0,1);
      uVar11 = 0;
      while( true ) {
        while( true ) {
          IoReuseIrp(*(undefined8 *)(param_1 + 0x10a0),0);
          *(void **)(*(longlong *)(param_1 + 0x10a0) + 0x98) = SystemReserved1[0xf];
          *(longlong *)(*(longlong *)(param_1 + 0x10a0) + 8) = lVar6;
          lVar2 = *(longlong *)(*(longlong *)(param_1 + 0x10a0) + 0xb8);
          *(code **)(lVar2 + -0x10) = FUN_1c0002e70;
          *(longlong *)(lVar2 + -8) = param_1;
          *(undefined *)(lVar2 + -0x45) = 0xe0;
          lVar2 = *(longlong *)(*(longlong *)(param_1 + 0x10a0) + 0xb8);
          *(undefined8 *)(lVar2 + -0x18) = *(undefined8 *)(param_1 + 0x1098);
          *(undefined *)(lVar2 + -0x48) = 3;
          *(uint *)(lVar2 + -0x40) = (uint)*(ushort *)(*(longlong *)(param_1 + 0x1080) + 4);
          *(undefined8 *)(lVar2 + -0x30) = 0;
          KeResetEvent(param_1 + 0x1048);
          iVar5 = IofCallDriver(*(undefined8 *)(param_1 + 0x10));
          FUN_1c0001060(lVar1);
          if (iVar5 == 0x103) {
            KeWaitForSingleObject(param_1 + 0x1048,0,0,0,0);
            iVar5 = *(int *)(*(longlong *)(param_1 + 0x10a0) + 0x30);
          }
          if (iVar5 == 0) break;
          if (((iVar5 == -0x3fffff63) || (iVar5 == -0x3ffffee0)) ||
             (((short)uVar11 == 9 || (cVar4 = FUN_1c0001008(lVar1), cVar4 == '\0'))))
          goto LAB_1c0003156;
          uVar11 = (ulonglong)(ushort)((short)uVar11 + 2);
        }
        uVar12 = 0;
        cVar4 = FUN_1c0001008(lVar1);
        if (cVar4 == '\0') break;
        uVar7 = 0;
        do {
          if (*(ushort *)(param_1 + 0x10b8 + (ulonglong)uVar7 * 2) ==
              (ushort)**(byte **)(param_1 + 0x830)) break;
          uVar7 = uVar7 + 1;
        } while (uVar7 < 0x100);
        uVar11 = uVar8;
        if (((uVar7 != 0x100) &&
            (plVar3 = *(longlong **)(param_1 + 0x30 + (ulonglong)uVar7 * 8), uVar11 = uVar12,
            plVar3 != (longlong *)0x0)) &&
           (uVar12 = uVar8, uVar10 = uVar8, *(short *)(plVar3 + 1) != 0)) {
          do {
            FUN_1c0003970(*(longlong **)(uVar12 + *plVar3));
            uVar9 = (int)uVar10 + 1;
            uVar12 = uVar12 + 8;
            uVar10 = (ulonglong)uVar9;
          } while ((int)uVar9 < (int)(uint)*(ushort *)(plVar3 + 1));
        }
      }
LAB_1c0003156:
      MmUnlockPages(lVar6);
      IoFreeMdl(lVar6);
    }
  }
  *(undefined2 *)(*(longlong *)(lVar1 + 0xf8) + 0x60) = 0;
  PsTerminateSystemThread(0);
  return;
}



undefined8 * FUN_1c00031a4(undefined8 *param_1,longlong param_2,ushort param_3,short param_4)

{
  ushort uVar1;
  longlong *plVar2;
  undefined2 *puVar3;
  undefined2 *puVar4;
  longlong *plVar5;
  ushort uVar6;
  ulonglong uVar7;
  ushort uVar8;
  
  plVar2 = (longlong *)0x0;
  *param_1 = 0;
  uVar8 = 0;
  uVar7 = 0;
  *(undefined2 *)(param_1 + 1) = 0;
  uVar6 = 1;
  if (param_4 == -1) {
    plVar2 = (longlong *)ExAllocatePoolWithTag(0x200,8);
    if (plVar2 == (longlong *)0x0) {
      return param_1;
    }
    puVar3 = (undefined2 *)FUN_1c0001720(0x28);
    puVar4 = (undefined2 *)0x0;
    if (puVar3 != (undefined2 *)0x0) {
      puVar4 = FUN_1c0003508(puVar3,param_2,param_3,0);
    }
    *plVar2 = (longlong)puVar4;
    plVar5 = plVar2;
    uVar1 = uVar6;
    if (puVar4 == (undefined2 *)0x0) goto LAB_1c0003332;
  }
  else {
    uVar1 = 0;
    if (1 < param_3) {
      plVar5 = plVar2;
      do {
        uVar8 = (ushort)uVar7;
        plVar2 = plVar5;
        if ((uint)*(ushort *)(param_2 + 4 + (ulonglong)uVar6 * 0x18) == (int)param_4) {
          plVar2 = (longlong *)ExAllocatePoolWithTag(0x200,uVar7 * 8 + 8);
          if (plVar2 == (longlong *)0x0) goto LAB_1c0003332;
          if (uVar8 != 0) {
            FUN_1c0005a40(plVar2,plVar5,uVar7 * 8);
            ExFreePoolWithTag(plVar5,0x48746142);
          }
          puVar3 = (undefined2 *)FUN_1c0001720(0x28);
          puVar4 = (undefined2 *)0x0;
          if (puVar3 != (undefined2 *)0x0) {
            puVar4 = FUN_1c0003508(puVar3,param_2,param_3,uVar6);
          }
          plVar2[uVar7] = (longlong)puVar4;
          plVar5 = plVar2;
          if (puVar4 == (undefined2 *)0x0) goto LAB_1c0003332;
          uVar7 = (ulonglong)(ushort)(uVar8 + 1);
        }
        uVar6 = uVar6 + 1;
        plVar5 = plVar2;
        uVar1 = (ushort)uVar7;
      } while (uVar6 < param_3);
    }
  }
  uVar8 = uVar1;
  *param_1 = plVar2;
  *(ushort *)(param_1 + 1) = uVar8;
  plVar5 = (longlong *)0x0;
LAB_1c0003332:
  if (plVar5 != (longlong *)0x0) {
    if (uVar8 != 0) {
      uVar7 = (ulonglong)uVar8;
      plVar2 = plVar5;
      do {
        if (*plVar2 != 0) {
          FUN_1c0003398(*plVar2);
        }
        plVar2 = plVar2 + 1;
        uVar7 = uVar7 - 1;
      } while (uVar7 != 0);
    }
    ExFreePoolWithTag(plVar5,0x48746142,0);
  }
  return param_1;
}



longlong FUN_1c0003398(longlong param_1)

{
  longlong *plVar1;
  longlong *plVar2;
  longlong lVar3;
  ushort uVar4;
  
  plVar1 = *(longlong **)(param_1 + 8);
  if (plVar1 != (longlong *)0x0) {
    while (*(short *)(plVar1 + 1) != 0) {
      uVar4 = *(short *)(plVar1 + 1) - 1;
      *(ushort *)(plVar1 + 1) = uVar4;
      plVar2 = *(longlong **)(*plVar1 + (ulonglong)uVar4 * 8);
      if (plVar2 != (longlong *)0x0) {
        lVar3 = *plVar2;
        if (lVar3 != 0) {
          if (*(longlong *)(lVar3 + 0x18) != 0) {
            ExFreePoolWithTag(*(longlong *)(lVar3 + 0x18),0);
            *(undefined8 *)(lVar3 + 0x18) = 0;
          }
          ExFreePoolWithTag(lVar3);
        }
        ExFreePoolWithTag(plVar2);
      }
    }
    if (*plVar1 != 0) {
      ExFreePoolWithTag(*plVar1,0);
    }
    ExFreePoolWithTag(plVar1,0);
  }
  plVar1 = *(longlong **)(param_1 + 0x10);
  if (plVar1 != (longlong *)0x0) {
    FUN_1c00034a8(plVar1);
    ExFreePoolWithTag(plVar1,0);
  }
  ExFreePoolWithTag(param_1,0);
  return param_1;
}



void FUN_1c00034a8(longlong *param_1)

{
  longlong lVar1;
  ushort uVar2;
  ulonglong uVar3;
  
  uVar3 = (ulonglong)*(ushort *)(param_1 + 1);
  while ((short)uVar3 != 0) {
    uVar2 = (short)uVar3 - 1;
    uVar3 = (ulonglong)uVar2;
    *(ushort *)(param_1 + 1) = uVar2;
    lVar1 = *(longlong *)(*param_1 + uVar3 * 8);
    if (lVar1 != 0) {
      FUN_1c0003398(lVar1);
      uVar3 = (ulonglong)*(ushort *)(param_1 + 1);
    }
  }
  if (*param_1 != 0) {
    ExFreePoolWithTag(*param_1,0);
  }
  return;
}



undefined2 * FUN_1c0003508(undefined2 *param_1,longlong param_2,ushort param_3,ushort param_4)

{
  undefined8 *puVar1;
  longlong *plVar2;
  
  plVar2 = (longlong *)0x0;
  *(undefined8 *)(param_1 + 4) = 0;
  *(undefined8 *)(param_1 + 8) = 0;
  puVar1 = (undefined8 *)FUN_1c0001720(0x10);
  if (puVar1 != (undefined8 *)0x0) {
    plVar2 = FUN_1c00031a4(puVar1,param_2,param_3,param_4);
  }
  if (plVar2 != (longlong *)0x0) {
    if (*(short *)(plVar2 + 1) == 0) {
      FUN_1c00029f4(plVar2);
    }
    else {
      *(longlong **)(param_1 + 8) = plVar2;
    }
  }
  *param_1 = *(undefined2 *)(param_2 + (ulonglong)param_4 * 0x18);
  param_1[1] = *(undefined2 *)(param_2 + 2 + (ulonglong)param_4 * 0x18);
  param_1[0xc] = param_4;
  return param_1;
}



void FUN_1c00035b8(longlong param_1,longlong *param_2)

{
  byte bVar1;
  short sVar2;
  longlong lVar3;
  undefined2 uVar4;
  ushort uVar5;
  ushort uVar6;
  uint uVar7;
  undefined8 uVar8;
  undefined8 *puVar9;
  uint *puVar10;
  undefined8 *puVar11;
  undefined8 *puVar12;
  longlong *plVar13;
  int iVar14;
  ushort uVar15;
  undefined8 *puVar16;
  longlong *local_res8;
  
  local_res8 = (longlong *)0x0;
  uVar15 = 0;
  uVar8 = FUN_1c000234c(param_2,param_2,*(short *)(param_1 + 0x18),0,&local_res8);
  while (puVar12 = (undefined8 *)0x0, (char)uVar8 != '\0') {
    if (*(longlong *)(param_1 + 8) == 0) {
      puVar9 = (undefined8 *)FUN_1c0001720(0x10);
      puVar11 = puVar12;
      if (puVar9 != (undefined8 *)0x0) {
        *(undefined2 *)(puVar9 + 1) = 0;
        *puVar9 = 0;
        puVar11 = puVar9;
      }
      *(undefined8 **)(param_1 + 8) = puVar11;
      plVar13 = local_res8;
      if (puVar11 == (undefined8 *)0x0) goto LAB_1c00038be;
    }
    puVar9 = (undefined8 *)FUN_1c0001720(0x20);
    plVar13 = local_res8;
    puVar11 = puVar12;
    if (puVar9 != (undefined8 *)0x0) {
      iVar14 = *(int *)(local_res8 + 3);
      if (iVar14 == 1) {
LAB_1c00036a7:
        puVar16 = (undefined8 *)local_res8[2];
        *(undefined4 *)puVar9 = *(undefined4 *)((longlong)puVar16 + 0x24);
        *(undefined2 *)((longlong)puVar9 + 4) = *(undefined2 *)(puVar16 + 4);
        *(undefined4 *)(puVar9 + 1) = *(undefined4 *)(puVar16 + 5);
        *(undefined4 *)((longlong)puVar9 + 0xc) = *(undefined4 *)((longlong)puVar16 + 0x2c);
        *(undefined2 *)(puVar9 + 2) = *(undefined2 *)((longlong)puVar16 + 6);
        *(ushort *)((longlong)puVar9 + 0x12) = (ushort)*(byte *)((longlong)puVar16 + 2);
        *(undefined2 *)((longlong)puVar9 + 0x14) = *(undefined2 *)(puVar16 + 7);
        uVar4 = *(undefined2 *)puVar16;
LAB_1c00036e7:
        *(undefined2 *)((longlong)puVar9 + 0x16) = uVar4;
      }
      else {
        puVar16 = puVar12;
        if (iVar14 == 2) {
LAB_1c0003676:
          puVar12 = (undefined8 *)local_res8[1];
          *(undefined2 *)((longlong)puVar9 + 4) = 0;
          *(undefined4 *)puVar9 = 0;
          puVar9[1] = 0;
          *(undefined2 *)(puVar9 + 2) = *(undefined2 *)((longlong)puVar12 + 6);
          *(ushort *)((longlong)puVar9 + 0x12) = (ushort)*(byte *)((longlong)puVar12 + 2);
          *(undefined2 *)((longlong)puVar9 + 0x14) = *(undefined2 *)(puVar12 + 7);
          uVar4 = *(undefined2 *)puVar12;
          goto LAB_1c00036e7;
        }
        if (iVar14 == 3) goto LAB_1c00036a7;
        if (iVar14 == 4) goto LAB_1c0003676;
        if (iVar14 == 5) goto LAB_1c00036a7;
        if (iVar14 == 6) goto LAB_1c0003676;
      }
      puVar10 = (uint *)FUN_1c0001720(4);
      if (puVar10 == (uint *)0x0) {
        puVar10 = (uint *)0x0;
      }
      else {
        *puVar10 = *puVar10 & 0xffffff80;
      }
      puVar9[3] = puVar10;
      puVar11 = puVar9;
      if (puVar10 != (uint *)0x0) {
        if ((iVar14 == 4) || (iVar14 == 3)) {
          *puVar10 = *puVar10 | 0x20;
          puVar10 = (uint *)puVar9[3];
        }
        if ((iVar14 - 2U & 0xfffffffb) == 0) {
          bVar1 = *(byte *)((longlong)puVar12 + 4);
LAB_1c0003741:
          if ((bVar1 & 1) != 0) {
            *puVar10 = *puVar10 | 4;
          }
        }
        else if ((iVar14 - 1U & 0xfffffffb) == 0) {
          bVar1 = *(byte *)((longlong)puVar16 + 4);
          goto LAB_1c0003741;
        }
        if (iVar14 == 1) {
          if (*(char *)((longlong)puVar16 + 4) < '\0') {
            *(uint *)puVar9[3] = *(uint *)puVar9[3] | 0x40;
            goto LAB_1c000375a;
          }
LAB_1c0003798:
          puVar10 = (uint *)puVar9[3];
          uVar7 = *puVar10 & 0xfffffffd | 1;
LAB_1c00037a4:
          *puVar10 = uVar7;
        }
        else {
LAB_1c000375a:
          if (iVar14 == 2) {
            if (-1 < *(char *)((longlong)puVar12 + 4)) goto LAB_1c0003798;
            *(uint *)puVar9[3] = *(uint *)puVar9[3] | 0x40;
          }
          if (0 < iVar14) {
            if (iVar14 < 3) goto LAB_1c0003798;
            if (4 < iVar14) {
              if (iVar14 < 7) {
                *(uint *)puVar9[3] = *(uint *)puVar9[3] | 3;
              }
              goto LAB_1c00037a6;
            }
            puVar10 = (uint *)puVar9[3];
            uVar7 = *puVar10 & 0xfffffffe | 2;
            goto LAB_1c00037a4;
          }
        }
LAB_1c00037a6:
        *(uint *)puVar9[3] = *(uint *)puVar9[3] | 0x10;
      }
    }
    puVar12 = (undefined8 *)0x0;
    *plVar13 = (longlong)puVar11;
    plVar13[5] = (longlong)param_2;
    if (*(int *)(plVar13 + 3) - 3U < 2) {
      uVar5 = 0;
      while( true ) {
        sVar2 = *(short *)((longlong)param_2 + (ulonglong)uVar5 * 2 + 0x10b8);
        uVar6 = uVar5;
        if (sVar2 == 0) break;
        if ((sVar2 == *(short *)((longlong)puVar11 + 0x12)) ||
           (uVar5 = uVar5 + 1, uVar6 = 0, 0xff < uVar5)) goto LAB_1c0003806;
      }
      *(short *)((longlong)param_2 + (ulonglong)uVar5 * 2 + 0x10b8) =
           *(short *)((longlong)puVar11 + 0x12);
LAB_1c0003806:
      puVar11 = (undefined8 *)param_2[(ulonglong)uVar6 + 6];
      if ((undefined8 *)param_2[(ulonglong)uVar6 + 6] == (undefined8 *)0x0) {
        puVar11 = (undefined8 *)FUN_1c0001720(0x10);
        if (puVar11 != (undefined8 *)0x0) {
          *(undefined2 *)(puVar11 + 1) = 0;
          *puVar11 = 0;
          puVar12 = puVar11;
        }
        param_2[(ulonglong)uVar6 + 6] = (longlong)puVar12;
        puVar11 = puVar12;
        if (puVar12 == (undefined8 *)0x0) goto LAB_1c00038be;
      }
      FUN_1c0003f80(puVar11,plVar13);
    }
    uVar15 = uVar15 + 1;
    FUN_1c0003f80(*(undefined8 **)(param_1 + 8),plVar13);
    local_res8 = (longlong *)0x0;
    uVar8 = FUN_1c000234c(param_2,plVar13,*(short *)(param_1 + 0x18),uVar15,&local_res8);
  }
  plVar13 = local_res8;
  if ((*(longlong *)(param_1 + 0x10) != 0) &&
     (iVar14 = 0, *(short *)(*(longlong *)(param_1 + 0x10) + 8) != 0)) {
    do {
      FUN_1c00035b8(*(longlong *)(**(longlong **)(param_1 + 0x10) + (longlong)puVar12),param_2);
      puVar12 = puVar12 + 1;
      iVar14 = iVar14 + 1;
      plVar13 = local_res8;
    } while (iVar14 < (int)(uint)*(ushort *)(*(longlong *)(param_1 + 0x10) + 8));
  }
LAB_1c00038be:
  if (plVar13 != (longlong *)0x0) {
    lVar3 = *plVar13;
    if (lVar3 != 0) {
      if (*(longlong *)(lVar3 + 0x18) != 0) {
        ExFreePoolWithTag(*(longlong *)(lVar3 + 0x18),0);
        *(undefined8 *)(lVar3 + 0x18) = 0;
      }
      ExFreePoolWithTag(lVar3,0);
    }
    ExFreePoolWithTag(plVar13,0);
  }
  return;
}



longlong FUN_1c000392c(longlong param_1)

{
  longlong lVar1;
  
  lVar1 = *(longlong *)(param_1 + 0x10);
  *(undefined8 *)(param_1 + 0x10) = 0;
  if (lVar1 != 0) {
    FUN_1c000392c(lVar1);
  }
  ExFreePoolWithTag(param_1,0);
  return param_1;
}



// WARNING: Function: _guard_dispatch_icall replaced with injection: guard_dispatch_icall

ulonglong FUN_1c0003970(longlong *param_1)

{
  byte bVar1;
  longlong lVar2;
  char *pcVar3;
  longlong lVar4;
  uint uVar5;
  int iVar6;
  short *in_RAX;
  code *pcVar7;
  undefined8 uVar8;
  undefined4 extraout_var;
  short *psVar9;
  int iVar10;
  ulonglong uVar11;
  uint local_res8 [2];
  int local_res10 [2];
  
  iVar6 = *(int *)(param_1 + 3);
  iVar10 = 0;
  local_res8[0] = 0;
  if (iVar6 < 1) goto LAB_1c0003a24;
  if (iVar6 < 3) {
    in_RAX = (short *)*param_1;
    bVar1 = *(byte *)(in_RAX + 9);
    uVar11 = (ulonglong)bVar1;
    if (*(longlong *)(param_1[5] + 0x838 + uVar11 * 8) == 0) {
      uVar8 = ExAllocatePoolWithTag
                        (0x200,(ulonglong)*(ushort *)(*(longlong *)(param_1[5] + 0x1080) + 8) + 1,
                         0x48746142);
      *(undefined8 *)(param_1[5] + 0x838 + uVar11 * 8) = uVar8;
      in_RAX = (short *)param_1[5];
      if (*(void **)(in_RAX + uVar11 * 4 + 0x41c) == (void *)0x0) goto LAB_1c0003a24;
      memset(*(void **)(in_RAX + uVar11 * 4 + 0x41c),0,
             (ulonglong)*(ushort *)(*(longlong *)(in_RAX + 0x840) + 8) + 1);
      **(byte **)(param_1[5] + 0x838 + uVar11 * 8) = bVar1;
      lVar2 = param_1[5];
      FUN_1c00040b4(*(undefined8 *)(lVar2 + 0x10),0xb0192,0,0,
                    *(undefined8 *)(lVar2 + 0x838 + uVar11 * 8),
                    *(ushort *)(*(longlong *)(lVar2 + 0x1080) + 8) + 1,lVar2);
      in_RAX = (short *)*param_1;
    }
    if (*(uint **)(in_RAX + 0xc) == (uint *)0x0) goto LAB_1c0003a24;
    if ((**(uint **)(in_RAX + 0xc) >> 6 & 1) != 0) {
      memset(*(void **)(param_1[5] + 0x838 + uVar11 * 8),0,
             (ulonglong)*(ushort *)(*(longlong *)(param_1[5] + 0x1080) + 8) + 1);
      **(byte **)(param_1[5] + 0x838 + uVar11 * 8) = bVar1;
      lVar2 = param_1[5];
      uVar5 = FUN_1c00040b4(*(undefined8 *)(lVar2 + 0x10),0xb0192,0,0,
                            *(undefined8 *)(lVar2 + 0x838 + uVar11 * 8),
                            *(ushort *)(*(longlong *)(lVar2 + 0x1080) + 8) + 1,lVar2);
      in_RAX = (short *)CONCAT44(extraout_var,uVar5);
      if ((int)uVar5 < 0) goto LAB_1c0003a24;
    }
    lVar2 = param_1[5];
    if (*(int *)(param_1 + 3) == 1) {
      lVar4 = *param_1;
      in_RAX = (short *)HidP_GetUsageValue(2,*(undefined2 *)(lVar4 + 0x16),
                                           *(undefined2 *)(lVar4 + 0x10),
                                           *(undefined2 *)(lVar4 + 0x14),local_res8,
                                           *(undefined8 *)(lVar2 + 0x1078),
                                           *(undefined8 *)(lVar2 + 0x838 + uVar11 * 8),
                                           *(undefined2 *)(*(longlong *)(lVar2 + 0x1080) + 8));
      if ((int)in_RAX < 0) goto LAB_1c0003a24;
    }
    else {
      local_res10[0] = HidP_MaxUsageListLength(2,0,*(undefined8 *)(lVar2 + 0x1078));
      uVar5 = local_res10[0] * 2;
      in_RAX = (short *)ExAllocatePoolWithTag(0x200,uVar5,0x48746142);
      if (in_RAX == (short *)0x0) goto LAB_1c0003a24;
      memset(in_RAX,0,(ulonglong)uVar5);
      lVar2 = param_1[5];
      iVar6 = HidP_GetUsages(2,*(undefined2 *)(*param_1 + 0x16),*(undefined2 *)(*param_1 + 0x10),
                             in_RAX,local_res10,*(undefined8 *)(lVar2 + 0x1078),
                             *(undefined8 *)(lVar2 + 0x838 + (ulonglong)bVar1 * 8),
                             *(undefined2 *)(*(longlong *)(lVar2 + 0x1080) + 8));
      if (iVar6 < 0) {
LAB_1c0003ade:
        in_RAX = (short *)ExFreePoolWithTag(in_RAX,0);
        goto LAB_1c0003a24;
      }
      if (0 < local_res10[0]) {
        psVar9 = in_RAX;
        do {
          if (*psVar9 == *(short *)(*param_1 + 0x14)) {
            local_res8[0] = 1;
            break;
          }
          iVar10 = iVar10 + 1;
          psVar9 = psVar9 + 1;
        } while (iVar10 < local_res10[0]);
      }
      ExFreePoolWithTag(in_RAX,0);
    }
    pcVar7 = (code *)(ulonglong)local_res8[0];
    *(uint *)(param_1 + 4) = local_res8[0];
  }
  else {
    if (4 < iVar6) goto LAB_1c0003a24;
    lVar2 = param_1[5];
    pcVar3 = *(char **)(lVar2 + 0x830);
    if (pcVar3 == (char *)0x0) goto LAB_1c0003a24;
    lVar4 = *param_1;
    in_RAX = (short *)0x0;
    if ((*pcVar3 == '\0') == (bool)*(char *)(lVar4 + 0x12)) goto LAB_1c0003a24;
    if (iVar6 == 3) {
      uVar5 = HidP_GetUsageValue(0,*(undefined2 *)(lVar4 + 0x16),*(undefined2 *)(lVar4 + 0x10),
                                 *(undefined2 *)(lVar4 + 0x14),local_res8,
                                 *(undefined8 *)(lVar2 + 0x1078),pcVar3,
                                 *(undefined2 *)(*(longlong *)(lVar2 + 0x1080) + 4));
      in_RAX = (short *)(ulonglong)(uVar5 & 0xc0000000);
      if ((uVar5 & 0xc0000000) == 0xc0000000) goto LAB_1c0003a24;
    }
    else {
      local_res10[0] = HidP_MaxUsageListLength(0,0,*(undefined8 *)(lVar2 + 0x1078));
      uVar5 = local_res10[0] << 2;
      in_RAX = (short *)ExAllocatePoolWithTag(0x200,uVar5,0x48746142);
      if (in_RAX == (short *)0x0) goto LAB_1c0003a24;
      memset(in_RAX,0,(ulonglong)uVar5);
      lVar2 = param_1[5];
      iVar6 = HidP_GetUsages(0,*(undefined2 *)(*param_1 + 0x16),*(undefined2 *)(*param_1 + 0x10),
                             in_RAX,local_res10,*(undefined8 *)(lVar2 + 0x1078),
                             *(undefined8 *)(lVar2 + 0x830),
                             *(undefined2 *)(*(longlong *)(lVar2 + 0x1080) + 4));
      if (iVar6 < 0) goto LAB_1c0003ade;
      if (0 < local_res10[0]) {
        psVar9 = in_RAX;
        do {
          if (*psVar9 == *(short *)(*param_1 + 0x14)) {
            local_res8[0] = 1;
            break;
          }
          iVar10 = iVar10 + 1;
          psVar9 = psVar9 + 2;
        } while (iVar10 < local_res10[0]);
      }
      ExFreePoolWithTag(in_RAX,0);
    }
    pcVar7 = (code *)(ulonglong)local_res8[0];
    if (*(uint *)(param_1 + 4) != local_res8[0]) {
      *(uint *)(param_1 + 4) = local_res8[0];
      in_RAX = (short *)*param_1;
      if (*(uint **)(in_RAX + 0xc) == (uint *)0x0) {
LAB_1c0003a24:
        return (ulonglong)in_RAX & 0xffffffffffffff00;
      }
      uVar5 = **(uint **)(in_RAX + 0xc) >> 5;
      pcVar7 = (code *)(ulonglong)uVar5;
      if ((uVar5 & 1) != 0) {
        pcVar7 = *(code **)(param_1[5] + 0x1088);
        if (pcVar7 != (code *)0x0) {
          pcVar7 = (code *)(*pcVar7)(*(undefined8 *)(param_1[5] + 0x1090),param_1);
        }
      }
    }
  }
  return CONCAT71((int7)((ulonglong)pcVar7 >> 8),1);
}



bool FUN_1c0003e40(longlong *param_1,undefined4 param_2)

{
  longlong lVar1;
  uint uVar2;
  undefined *puVar3;
  short sVar4;
  ushort uVar5;
  undefined8 in_stack_ffffffffffffffc8;
  undefined4 uVar6;
  
  uVar6 = (undefined4)((ulonglong)in_stack_ffffffffffffffc8 >> 0x20);
  if (1 < *(int *)(param_1 + 3) - 3U) {
    if (*(int *)(param_1 + 3) - 5U < 2) {
      uVar5 = *(ushort *)(*(longlong *)(param_1[5] + 0x1080) + 6);
      sVar4 = 1;
    }
    else {
      sVar4 = 2;
      uVar5 = *(short *)(*(longlong *)(param_1[5] + 0x1080) + 8) + 1;
    }
    puVar3 = (undefined *)ExAllocatePoolWithTag(0x200,(ulonglong)uVar5 + 1,0x48746142);
    if (puVar3 != (undefined *)0x0) {
      *puVar3 = *(undefined *)(*param_1 + 0x12);
      lVar1 = *param_1;
      HidP_SetUsageValue(sVar4,*(undefined2 *)(lVar1 + 0x16),*(undefined2 *)(lVar1 + 0x10),
                         *(undefined2 *)(lVar1 + 0x14),CONCAT44(uVar6,param_2),
                         *(undefined8 *)(param_1[5] + 0x1078),puVar3,uVar5 - 1);
      if (sVar4 == 1) {
        uVar2 = 0;
      }
      else {
        uVar2 = FUN_1c00040b4(*(undefined8 *)(param_1[5] + 0x10),0xb0191,puVar3,(uint)uVar5,puVar3,
                              (uint)uVar5,param_1[5]);
      }
      ExFreePoolWithTag(puVar3,0);
      return uVar2 == 0;
    }
  }
  return false;
}



void FUN_1c0003f80(undefined8 *param_1,longlong *param_2)

{
  undefined8 *puVar1;
  longlong lVar2;
  undefined8 *puVar3;
  
  puVar1 = (undefined8 *)*param_1;
  puVar3 = (undefined8 *)
           ExAllocatePoolWithTag(0x200,(ulonglong)*(ushort *)(param_1 + 1) * 8 + 8,0x48746142);
  *param_1 = puVar3;
  if (puVar3 != (undefined8 *)0x0) {
    if (puVar1 != (undefined8 *)0x0) {
      FUN_1c0005a40(puVar3,puVar1,(ulonglong)*(ushort *)(param_1 + 1) << 3);
      ExFreePoolWithTag(puVar1,0);
      puVar3 = (undefined8 *)*param_1;
    }
    if (puVar3 != (undefined8 *)0x0) {
      puVar3[*(ushort *)(param_1 + 1)] = param_2;
      *(short *)(param_1 + 1) = *(short *)(param_1 + 1) + 1;
      return;
    }
  }
  *param_1 = puVar1;
  if (param_2 != (longlong *)0x0) {
    lVar2 = *param_2;
    if (lVar2 != 0) {
      if (*(longlong *)(lVar2 + 0x18) != 0) {
        ExFreePoolWithTag(*(longlong *)(lVar2 + 0x18),0);
        *(undefined8 *)(lVar2 + 0x18) = 0;
      }
      ExFreePoolWithTag(lVar2,0);
    }
    ExFreePoolWithTag(param_2,0);
  }
  return;
}



ulonglong FUN_1c0004068(uint param_1,short param_2,short param_3)

{
  short sVar1;
  ulonglong uVar2;
  
  if (param_1 == 0) {
    return 0;
  }
  sVar1 = param_2 - param_3;
  if (sVar1 != 0) {
    if (sVar1 < 0) {
      uVar2 = (ulonglong)(ushort)-sVar1;
      do {
        param_1 = param_1 / 10;
        uVar2 = uVar2 - 1;
      } while (uVar2 != 0);
    }
    else {
      for (; 0 < sVar1; sVar1 = sVar1 + -1) {
        param_1 = param_1 * 10;
      }
    }
  }
  return (ulonglong)param_1;
}



uint FUN_1c00040b4(undefined8 param_1,undefined4 param_2,undefined8 param_3,undefined4 param_4,
                  undefined8 param_5,undefined4 param_6,longlong param_7)

{
  uint uVar1;
  longlong lVar2;
  undefined8 local_38;
  undefined8 uStack_30;
  undefined local_28 [32];
  
  local_38 = 0;
  uStack_30 = 0;
  KeInitializeEvent(local_28,0,0);
  lVar2 = IoBuildDeviceIoControlRequest
                    (param_2,param_1,param_3,param_4,param_5,param_6,0,local_28,&local_38);
  if (lVar2 == 0) {
    local_38._0_4_ = 0xc0000017;
  }
  else {
    if (param_7 != 0) {
      *(undefined8 *)(*(longlong *)(lVar2 + 0xb8) + -0x18) = *(undefined8 *)(param_7 + 0x1098);
    }
    uVar1 = IofCallDriver(param_1);
    if (uVar1 == 0x103) {
      KeWaitForSingleObject(local_28,0,0,0,0);
    }
    else if ((uVar1 & 0xc0000000) == 0xc0000000) {
      return uVar1;
    }
  }
  return (uint)local_38;
}



void * FUN_1c00041d4(undefined8 param_1,longlong param_2)

{
  ushort *puVar1;
  ushort *puVar2;
  void *_Dst;
  void *_Dst_00;
  void *pvVar3;
  
  pvVar3 = (void *)0x0;
  _Dst = (void *)ExAllocatePoolWithTag(0x200,0x78,0x48746142);
  if (_Dst == (void *)0x0) {
    return (void *)0x0;
  }
  memset(_Dst,0,0x78);
  puVar1 = (ushort *)(param_2 + 0x2e);
  _Dst_00 = pvVar3;
  if (*puVar1 != 0) {
    _Dst_00 = (void *)ExAllocatePoolWithTag(0x200,(ulonglong)*puVar1 * 0x48,0x48746142);
    *(void **)((longlong)_Dst + 0x18) = _Dst_00;
    if (_Dst_00 == (void *)0x0) goto LAB_1c00044e8;
    memset(_Dst_00,0,(ulonglong)*puVar1 * 0x48);
  }
  puVar2 = (ushort *)(param_2 + 0x30);
  if (*puVar2 != 0) {
    pvVar3 = (void *)ExAllocatePoolWithTag(0x200,(ulonglong)*puVar2 * 0x48,0x48746142);
    *(void **)((longlong)_Dst + 0x20) = pvVar3;
    if (pvVar3 == (void *)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
  }
  if (_Dst_00 != (void *)0x0) {
    HidP_GetButtonCaps(0,_Dst_00,puVar1,param_1);
  }
  if (pvVar3 != (void *)0x0) {
    HidP_GetValueCaps(0,pvVar3,puVar2,param_1);
  }
  puVar1 = (ushort *)(param_2 + 0x34);
  if (*puVar1 != 0) {
    pvVar3 = (void *)ExAllocatePoolWithTag(0x200,(ulonglong)*puVar1 * 0x48,0x48746142);
    *(void **)((longlong)_Dst + 0x40) = pvVar3;
    if (pvVar3 == (void *)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar1 * 0x48);
    HidP_GetButtonCaps(1,pvVar3,puVar1,param_1);
  }
  puVar1 = (ushort *)(param_2 + 0x36);
  if (*puVar1 != 0) {
    pvVar3 = (void *)ExAllocatePoolWithTag(0x200,(ulonglong)*puVar1 * 0x48,0x48746142);
    *(void **)((longlong)_Dst + 0x48) = pvVar3;
    if (pvVar3 == (void *)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar1 * 0x48);
    HidP_GetValueCaps(1,pvVar3,puVar1,param_1);
  }
  puVar2 = (ushort *)(param_2 + 0x3a);
  if (*puVar2 != 0) {
    pvVar3 = (void *)ExAllocatePoolWithTag(0x200,(ulonglong)*puVar2 * 0x48,0x48746142);
    *(void **)((longlong)_Dst + 0x68) = pvVar3;
    if (pvVar3 == (void *)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
    HidP_GetButtonCaps(2,pvVar3,puVar2,param_1);
  }
  puVar2 = (ushort *)(param_2 + 0x3c);
  if (*puVar2 == 0) {
    return _Dst;
  }
  pvVar3 = (void *)ExAllocatePoolWithTag(0x200,(ulonglong)*puVar2 * 0x48,0x48746142);
  *(void **)((longlong)_Dst + 0x70) = pvVar3;
  if (pvVar3 != (void *)0x0) {
    memset(pvVar3,0,(ulonglong)*puVar1 * 0x48);
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
    HidP_GetValueCaps(2,pvVar3,puVar2,param_1);
    return _Dst;
  }
LAB_1c00044e8:
  if (*(longlong *)((longlong)_Dst + 0x18) != 0) {
    ExFreePoolWithTag(*(longlong *)((longlong)_Dst + 0x18),0);
  }
  if (*(longlong *)((longlong)_Dst + 0x40) != 0) {
    ExFreePoolWithTag(*(longlong *)((longlong)_Dst + 0x40),0);
  }
  if (*(longlong *)((longlong)_Dst + 0x68) != 0) {
    ExFreePoolWithTag(*(longlong *)((longlong)_Dst + 0x68),0);
  }
  if (*(longlong *)((longlong)_Dst + 0x20) != 0) {
    ExFreePoolWithTag(*(longlong *)((longlong)_Dst + 0x20),0);
  }
  if (*(longlong *)((longlong)_Dst + 0x48) != 0) {
    ExFreePoolWithTag(*(longlong *)((longlong)_Dst + 0x48),0);
  }
  if (*(longlong *)((longlong)_Dst + 0x70) != 0) {
    ExFreePoolWithTag(*(longlong *)((longlong)_Dst + 0x70),0);
  }
  ExFreePoolWithTag(_Dst,0);
  return (void *)0x0;
}



uint FUN_1c00045b0(longlong param_1,ulonglong param_2)

{
  longlong lVar1;
  char cVar2;
  int iVar3;
  uint uVar4;
  longlong *plVar5;
  longlong *plVar6;
  undefined8 uVar7;
  longlong *plVar8;
  longlong lVar9;
  longlong *plVar10;
  uint unaff_EDI;
  bool bVar11;
  undefined8 local_res8;
  ulonglong local_res10;
  undefined8 in_stack_ffffffffffffff10;
  undefined4 uVar12;
  undefined8 local_e8;
  longlong *plStack_e0;
  undefined8 local_d8;
  undefined8 uStack_d0;
  undefined8 *local_c8;
  undefined8 uStack_c0;
  undefined8 local_b8;
  undefined8 uStack_b0;
  undefined8 local_a8;
  longlong local_a0;
  code *local_98;
  code *local_90;
  code *local_88;
  code *local_80;
  code *local_78;
  code *local_70;
  undefined8 local_68;
  undefined8 local_60;
  longlong local_58;
  undefined8 local_48;
  undefined8 uStack_40;
  
  uVar12 = (undefined4)((ulonglong)in_stack_ffffffffffffff10 >> 0x20);
  lVar1 = *(longlong *)(param_1 + 0x40);
  local_res10 = param_2;
  memset(&local_a8,0,0x58);
  plVar10 = (longlong *)0x0;
  local_e8 = 0;
  plStack_e0 = (longlong *)0x0;
  local_res10 = local_res10 & 0xffffffff00000000;
  local_d8 = 0;
  uStack_d0 = 0;
  local_res8 = 0;
  local_c8 = (undefined8 *)0x0;
  uStack_c0 = 0;
  local_b8 = 0;
  uStack_b0 = 0;
  local_48 = 0;
  uStack_40 = 0;
  iVar3 = IoGetDeviceProperty(*(undefined8 *)(lVar1 + 0xd8),0xb,0,0,&local_res10);
  if ((iVar3 != -0x3fffffdd) ||
     (plVar5 = (longlong *)ExAllocatePoolWithTag(0x200,local_res10 & 0xffffffff,0x48746142),
     plVar5 == (longlong *)0x0)) goto LAB_1c0004a26;
  uVar4 = IoGetDeviceProperty(*(undefined8 *)(lVar1 + 0xd8),0xb,local_res10 & 0xffffffff,plVar5,
                              &local_res10);
  plVar6 = plVar10;
  if ((uVar4 & 0xc0000000) == 0xc0000000) {
LAB_1c00049e5:
    if (plVar5 != (longlong *)0x0) {
      ExFreePoolWithTag(plVar5,0);
      plVar10 = (longlong *)0x0;
    }
LAB_1c00049fb:
    if (plVar6 == (longlong *)0x0) goto LAB_1c0004a26;
    FUN_1c0002a68(plVar6);
    ExFreePoolWithTag(plVar6,0);
  }
  else {
    local_e8 = CONCAT62(CONCAT42(local_e8._4_4_,(short)local_res10),(short)local_res10 + -2);
    *(void **)(lVar1 + 0x128) = SystemReserved1[0xf];
    local_c8 = &local_e8;
    local_d8 = CONCAT44(local_d8._4_4_,0x30);
    uStack_d0 = 0;
    uStack_c0 = CONCAT44(uStack_c0._4_4_,0x240);
    local_b8 = 0;
    uStack_b0 = 0;
    plStack_e0 = plVar5;
    uVar4 = ZwOpenFile(&local_res8,0x1f01ff,&local_d8,&local_48,3,CONCAT44(uVar12,0x40));
    ExFreePoolWithTag(plVar5,0);
    if (-1 < (int)uVar4) {
      uVar4 = ObReferenceObjectByHandle
                        (local_res8,0,*(undefined8 *)IoFileObjectType_exref,0,lVar1 + 0xf0,0);
      ZwClose(local_res8);
    }
    *(undefined8 *)(lVar1 + 0x128) = 0;
    if ((uVar4 & 0xc0000000) == 0xc0000000) {
      return unaff_EDI;
    }
    plVar5 = (longlong *)FUN_1c0001720(0x12b8);
    if (plVar5 != (longlong *)0x0) {
      plVar8 = plVar5 + 0x217;
      lVar9 = 0x100;
      plVar6 = plVar5 + 0x107;
      do {
        plVar6[-0x101] = 0;
        *plVar6 = 0;
        plVar6 = plVar6 + 1;
        *(undefined2 *)plVar8 = 0;
        plVar8 = (longlong *)((longlong)plVar8 + 2);
        lVar9 = lVar9 + -1;
      } while (lVar9 != 0);
      plVar5[0x207] = 0;
      plVar5[0x106] = 0;
      plVar5[0x211] = 0;
      *plVar5 = 0;
      plVar5[5] = 0;
      plVar5[0x20f] = 0;
      plVar5[0x210] = 0;
      *(undefined *)(plVar5 + 0x208) = 0;
      plVar6 = plVar5;
    }
    if (plVar6 == (longlong *)0x0) goto LAB_1c0004a26;
    plVar6[0x213] = *(longlong *)(lVar1 + 0xf0);
    plVar6[2] = *(longlong *)(lVar1 + 0xe8);
    plVar6[1] = *(longlong *)(lVar1 + 0xe0);
    plVar6[0x214] = 0;
    cVar2 = FUN_1c0002700(plVar6,*(undefined8 *)(lVar1 + 0xd8));
    if (cVar2 == '\0') goto LAB_1c00049fb;
    plVar5 = plVar10;
    if ((*(short *)(plVar6 + 4) != 0x84) || (*(short *)((longlong)plVar6 + 0x22) != 4))
    goto LAB_1c00049e5;
    plVar5 = (longlong *)FUN_1c0001720(0x90);
    if (plVar5 != (longlong *)0x0) {
      plVar5[4] = 0;
      plVar5[5] = 0;
      plVar5[6] = 0;
      plVar5[7] = 0;
      plVar5[8] = 0;
      plVar5[9] = 0;
      *(undefined4 *)(plVar5 + 10) = 0;
      DAT_1c0007080 = DAT_1c0007080 + 1;
      *plVar5 = 0;
      *(short *)(plVar5 + 0xc) = DAT_1c0007080;
      plVar5[3] = 0;
      *(undefined *)((longlong)plVar5 + 0x11) = 0;
      plVar5[0xd] = 0;
      plVar5[0xe] = 0;
      plVar5[0xf] = 0;
      plVar5[0x10] = 0;
      plVar5[1] = 0;
      plVar10 = plVar5;
    }
    if (plVar10 == (longlong *)0x0) goto LAB_1c00049fb;
    plVar10[1] = (longlong)plVar6;
    uVar7 = FUN_1c0004de4((longlong)plVar10);
    if ((char)uVar7 != '\0') {
      local_a8 = 0x10001;
      local_98 = FUN_1c0001b20;
      local_90 = FUN_1c0001d80;
      local_88 = FUN_1c0001710;
      local_80 = FUN_1c0001ce0;
      local_78 = FUN_1c0001b70;
      local_70 = FUN_1c0001cc0;
      local_68 = *(undefined8 *)(lVar1 + 0xd8);
      local_60 = 0;
      *(code **)(plVar10[1] + 0x1088) = FUN_1c0001a50;
      *(longlong *)(plVar10[1] + 0x1090) = lVar1;
      *(longlong **)(lVar1 + 0xf8) = plVar10;
      *(undefined4 *)(lVar1 + 0x158) = 1;
      *(undefined *)(lVar1 + 0x178) = 0;
      local_a0 = lVar1;
      local_58 = param_1;
      KeInitializeEvent(lVar1 + 0x160,1,0);
      iVar3 = BatteryClassInitializeDevice(&local_a8,*(undefined8 *)(lVar1 + 0xf8));
      if (-1 < iVar3) {
        FUN_1c0002d30(*(longlong *)(*(longlong *)(lVar1 + 0xf8) + 8));
      }
      goto LAB_1c0004a26;
    }
  }
  if (plVar10 != (longlong *)0x0) {
    FUN_1c0004a74((longlong)plVar10);
  }
LAB_1c0004a26:
  LOCK();
  bVar11 = *(int *)(lVar1 + 0x198) == 0;
  if (bVar11) {
    *(int *)(lVar1 + 0x198) = 1;
  }
  UNLOCK();
  if (bVar11) {
    KeSetEvent(lVar1 + 0x180,0,0);
  }
  return unaff_EDI;
}



longlong FUN_1c0004a74(longlong param_1)

{
  longlong *plVar1;
  longlong lVar2;
  
  plVar1 = *(longlong **)(param_1 + 8);
  if (plVar1 != (longlong *)0x0) {
    FUN_1c0002a68(plVar1);
    ExFreePoolWithTag(plVar1,0);
    *(undefined8 *)(param_1 + 8) = 0;
  }
  lVar2 = *(longlong *)(param_1 + 0x68);
  if (lVar2 != 0) {
    if ((*(char *)(lVar2 + 0x14) == '\x01') && (*(longlong *)(lVar2 + 8) != 0)) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 8),0);
    }
    ExFreePoolWithTag(lVar2,0);
    *(undefined8 *)(param_1 + 0x68) = 0;
  }
  lVar2 = *(longlong *)(param_1 + 0x70);
  if (lVar2 != 0) {
    if ((*(char *)(lVar2 + 0x14) == '\x01') && (*(longlong *)(lVar2 + 8) != 0)) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 8),0);
    }
    ExFreePoolWithTag(lVar2,0);
    *(undefined8 *)(param_1 + 0x70) = 0;
  }
  lVar2 = *(longlong *)(param_1 + 0x78);
  if (lVar2 != 0) {
    if ((*(char *)(lVar2 + 0x14) == '\x01') && (*(longlong *)(lVar2 + 8) != 0)) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 8),0);
    }
    ExFreePoolWithTag(lVar2,0);
    *(undefined8 *)(param_1 + 0x78) = 0;
  }
  lVar2 = *(longlong *)(param_1 + 0x80);
  if (lVar2 != 0) {
    if ((*(char *)(lVar2 + 0x14) == '\x01') && (*(longlong *)(lVar2 + 8) != 0)) {
      ExFreePoolWithTag(*(longlong *)(lVar2 + 8),0);
    }
    ExFreePoolWithTag(lVar2,0);
    *(undefined8 *)(param_1 + 0x80) = 0;
  }
  ExFreePoolWithTag(param_1,0);
  return param_1;
}



undefined8 FUN_1c0004bc4(longlong param_1)

{
  int *piVar1;
  int iVar2;
  longlong lVar3;
  longlong lVar4;
  char cVar5;
  longlong *plVar6;
  
  lVar3 = *(longlong *)(param_1 + 0x40);
  cVar5 = FUN_1c0001008(lVar3);
  if (cVar5 == '\0') {
    return 0;
  }
  *(undefined *)(lVar3 + 0x106) = 0;
  *(undefined *)(lVar3 + 0x178) = 1;
  LOCK();
  *(int *)(lVar3 + 0x158) = *(int *)(lVar3 + 0x158) + -1;
  UNLOCK();
  LOCK();
  piVar1 = (int *)(lVar3 + 0x158);
  iVar2 = *piVar1;
  *piVar1 = *piVar1 + -1;
  UNLOCK();
  if (1 < iVar2) {
    KeWaitForSingleObject(lVar3 + 0x160,0,0,0,0);
  }
  plVar6 = *(longlong **)(lVar3 + 0xf8);
  if ((plVar6 != (longlong *)0x0) && (*plVar6 != 0)) {
    BatteryClassUnload();
    plVar6 = *(longlong **)(lVar3 + 0xf8);
  }
  if (plVar6 != (longlong *)0x0) {
    if ((plVar6[1] != 0) && (*(longlong *)(plVar6[1] + 0x10a0) != 0)) {
      IoCancelIrp();
      plVar6 = *(longlong **)(lVar3 + 0xf8);
    }
    if (((plVar6 != (longlong *)0x0) && (plVar6[1] != 0)) &&
       (lVar4 = *(longlong *)(plVar6[1] + 0x1038), lVar4 != 0)) {
      KeWaitForSingleObject(lVar4,0,0,0,0);
      ObfDereferenceObject(*(undefined8 *)(*(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8) + 0x1038))
      ;
      *(undefined8 *)(*(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8) + 0x1038) = 0;
      plVar6 = *(longlong **)(lVar3 + 0xf8);
      goto LAB_1c0004cf7;
    }
  }
  if (((plVar6 != (longlong *)0x0) && (plVar6[1] != 0)) && (*(char *)(plVar6[1] + 0x1040) != '\0'))
  {
    return 0xc0000001;
  }
LAB_1c0004cf7:
  if (plVar6 != (longlong *)0x0) {
    if ((plVar6[1] != 0) && (lVar4 = *(longlong *)(plVar6[1] + 0x10a0), lVar4 != 0)) {
      IoFreeIrp(lVar4);
      *(undefined8 *)(*(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8) + 0x10a0) = 0;
      plVar6 = *(longlong **)(lVar3 + 0xf8);
    }
    if (plVar6 != (longlong *)0x0) {
      FUN_1c0005734((longlong)plVar6,0xc,(undefined4 *)(lVar3 + 0x108),'\x01');
    }
  }
  if (*(longlong *)(lVar3 + 0xf0) != 0) {
    ObfDereferenceObject();
    if ((*(longlong *)(lVar3 + 0xf8) != 0) &&
       (lVar4 = *(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8), lVar4 != 0)) {
      *(undefined8 *)(lVar4 + 0x1098) = 0;
    }
  }
  if (*(longlong *)(lVar3 + 0xf8) != 0) {
    FUN_1c0004a74(*(longlong *)(lVar3 + 0xf8));
    *(undefined8 *)(lVar3 + 0xf8) = 0;
  }
  *(undefined *)(lVar3 + 0x104) = 0;
  return 0;
}



undefined8 FUN_1c0004de4(longlong param_1)

{
  char cVar1;
  char cVar2;
  longlong *plVar3;
  ulonglong uVar4;
  ushort *puVar5;
  undefined8 uVar6;
  byte bVar7;
  short sVar8;
  byte bVar9;
  uint uVar10;
  uint uVar11;
  short sVar12;
  uint local_res8 [2];
  undefined4 *local_res10;
  
  *(undefined4 *)(param_1 + 0x30) = 0xa0000000;
  local_res8[0] = 0;
  local_res10 = (undefined4 *)((ulonglong)local_res10 & 0xffffffff00000000);
  FUN_1c0005734(param_1,0xd,local_res8,'\0');
  if (local_res8[0] == 2) {
    *(uint *)(param_1 + 0x30) = *(uint *)(param_1 + 0x30) | 0x40000000;
    *(undefined *)(param_1 + 0x11) = 1;
  }
  cVar1 = FUN_1c0005734(param_1,3,(undefined4 *)&local_res10,'\0');
  sVar12 = 0;
  if (cVar1 == '\0') {
    cVar1 = FUN_1c0005734(param_1,5,(undefined4 *)&local_res10,'\0');
    plVar3 = (longlong *)FUN_1c00055b4(param_1,5);
    if (plVar3 == (longlong *)0x0) {
      sVar8 = 0;
    }
    else {
      sVar8 = *(short *)(*plVar3 + 4);
    }
    if (cVar1 == '\0') {
      local_res10 = (undefined4 *)CONCAT44(local_res10._4_4_,0x18);
      sVar8 = sVar12;
    }
  }
  else {
    plVar3 = (longlong *)FUN_1c00055b4(param_1,3);
    sVar8 = sVar12;
    if (plVar3 != (longlong *)0x0) {
      sVar8 = *(short *)(*plVar3 + 4);
    }
  }
  uVar4 = FUN_1c0004068((uint)local_res10,sVar8,4);
  *(int *)(param_1 + 0x28) = (int)uVar4;
  cVar1 = FUN_1c0005734(param_1,0x14,local_res8,'\0');
  uVar11 = 0xffffffff;
  if (cVar1 != '\0') {
    uVar11 = local_res8[0];
  }
  bVar9 = 0;
  if (*(char *)(param_1 + 0x11) == '\0') {
    plVar3 = (longlong *)FUN_1c00055b4(param_1,0x14);
    sVar8 = sVar12;
    if (plVar3 != (longlong *)0x0) {
      sVar8 = *(short *)(*plVar3 + 4);
    }
    uVar4 = FUN_1c0004068(uVar11,sVar8,-2);
    *(uint *)(param_1 + 0x3c) =
         (uint)((int)((uVar4 & 0xffffffff) / 100) * *(int *)(param_1 + 0x28)) / 0xe10;
  }
  else {
    *(uint *)(param_1 + 0x3c) = uVar11;
  }
  *(undefined *)(param_1 + 0x34) = 1;
  puVar5 = FUN_1c00053cc(param_1,0x16);
  if (puVar5 != (ushort *)0x0) {
    local_res10 = (undefined4 *)0x0;
    uVar6 = FUN_1c00018e0(puVar5,&local_res10);
    if (((uint)uVar6 & 0xc0000000) != 0xc0000000) {
      *(undefined4 *)(param_1 + 0x38) = *local_res10;
      ExFreePoolWithTag(local_res10,0);
      goto LAB_1c0004f7c;
    }
  }
  *(undefined4 *)(param_1 + 0x38) = 0;
LAB_1c0004f7c:
  if (puVar5 != (ushort *)0x0) {
    if ((*(char *)(puVar5 + 10) == '\x01') && (*(longlong *)(puVar5 + 4) != 0)) {
      ExFreePoolWithTag(*(longlong *)(puVar5 + 4),0);
    }
    ExFreePoolWithTag(puVar5,0);
  }
  puVar5 = FUN_1c00053cc(param_1,0xb);
  *(ushort **)(param_1 + 0x68) = puVar5;
  puVar5 = FUN_1c00053cc(param_1,0x1a);
  *(ushort **)(param_1 + 0x70) = puVar5;
  puVar5 = FUN_1c00053cc(param_1,10);
  *(ushort **)(param_1 + 0x78) = puVar5;
  puVar5 = FUN_1c00053cc(param_1,9);
  *(ushort **)(param_1 + 0x80) = puVar5;
  cVar1 = FUN_1c0005734(param_1,0x15,local_res8,'\0');
  bVar7 = bVar9;
  sVar8 = sVar12;
  if (cVar1 != '\0') {
    bVar9 = (byte)(local_res8[0] >> 5) & 0xf;
    bVar7 = (byte)local_res8[0] & 0x1f;
    sVar8 = ((ushort)(local_res8[0] >> 9) & 0x7fff) + 0x7bc;
  }
  *(byte *)(param_1 + 0x88) = bVar7;
  *(byte *)(param_1 + 0x89) = bVar9;
  *(short *)(param_1 + 0x8a) = sVar8;
  cVar1 = FUN_1c0005734(param_1,0x12,local_res8,'\0');
  uVar11 = local_res8[0];
  if (cVar1 == '\0') {
    uVar11 = *(uint *)(param_1 + 0x3c);
  }
  if (*(char *)(param_1 + 0x11) == '\0') {
    plVar3 = (longlong *)FUN_1c00055b4(param_1,0x12);
    sVar8 = sVar12;
    if (plVar3 != (longlong *)0x0) {
      sVar8 = *(short *)(*plVar3 + 4);
    }
    uVar4 = FUN_1c0004068(uVar11,sVar8,-2);
    uVar11 = (uint)((int)((uVar4 & 0xffffffff) / 100) * *(int *)(param_1 + 0x28)) / 0xe10;
  }
  *(uint *)(param_1 + 0x40) = uVar11;
  cVar1 = FUN_1c0005734(param_1,0x17,local_res8,'\0');
  uVar11 = -(uint)(cVar1 != '\0') & local_res8[0];
  if (*(char *)(param_1 + 0x11) == '\0') {
    plVar3 = (longlong *)FUN_1c00055b4(param_1,0x17);
    sVar8 = sVar12;
    if (plVar3 != (longlong *)0x0) {
      sVar8 = *(short *)(*plVar3 + 4);
    }
    uVar4 = FUN_1c0004068(uVar11,sVar8,-2);
    uVar11 = (uint)((int)((uVar4 & 0xffffffff) / 100) * *(int *)(param_1 + 0x28)) / 0xe10;
  }
  *(uint *)(param_1 + 0x48) = uVar11;
  cVar2 = FUN_1c0005734(param_1,0xc,local_res8,'\0');
  uVar10 = -(uint)(cVar2 != '\0') & local_res8[0];
  uVar4 = *(ulonglong *)(*(longlong *)(*(longlong *)(param_1 + 8) + 8) + 0x40);
  uVar11 = *(uint *)(uVar4 + 0x108);
  if (uVar11 == 0xffffffff) {
    *(uint *)(uVar4 + 0x108) = uVar10;
    uVar11 = uVar10;
  }
  if (*(char *)(param_1 + 0x11) == '\0') {
    plVar3 = (longlong *)FUN_1c00055b4(param_1,0xc);
    if (plVar3 != (longlong *)0x0) {
      sVar12 = *(short *)(*plVar3 + 4);
    }
    uVar4 = FUN_1c0004068(uVar11,sVar12,-2);
    uVar11 = (int)((uVar4 & 0xffffffff) / 100) * *(int *)(param_1 + 0x28);
    uVar4 = (ulonglong)uVar11 * 0x91a2b3c5 & 0xffffffff;
    uVar11 = uVar11 / 0xe10;
  }
  *(uint *)(param_1 + 0x44) = uVar11;
  if (cVar1 == '\0') {
    if (cVar2 != '\0') {
      *(uint *)(param_1 + 0x48) = uVar11;
    }
  }
  else if (cVar2 == '\0') {
    uVar4 = (ulonglong)*(uint *)(param_1 + 0x48);
    *(uint *)(param_1 + 0x44) = *(uint *)(param_1 + 0x48);
  }
  *(undefined8 *)(param_1 + 0x4c) = 0;
  return CONCAT71((int7)(uVar4 >> 8),1);
}



// WARNING: Globals starting with '_' overlap smaller symbols at the same address

undefined8 FUN_1c00051f4(longlong param_1)

{
  char cVar1;
  int iVar2;
  longlong *plVar3;
  ulonglong uVar4;
  short sVar5;
  uint uVar6;
  int iVar7;
  bool bVar8;
  uint local_res8 [2];
  
  local_res8[0] = 0;
  if ((79999999 < (ulonglong)(_DAT_fffff78000000008 - *(longlong *)(param_1 + 0x18))) ||
     (*(char *)(param_1 + 0x10) == '\0')) {
    *(longlong *)(param_1 + 0x18) = _DAT_fffff78000000008;
    *(undefined *)(param_1 + 0x10) = 1;
    cVar1 = FUN_1c0005734(param_1,0x1b,local_res8,'\0');
    local_res8[0] = local_res8[0] & -(uint)(cVar1 != '\0');
    uVar6 = (uint)(local_res8[0] != 0);
    cVar1 = FUN_1c0005734(param_1,4,local_res8,'\0');
    if (cVar1 == '\0') {
      iVar7 = -0x80000000;
    }
    else {
      plVar3 = (longlong *)FUN_1c00055b4(param_1,4);
      if (plVar3 == (longlong *)0x0) {
        sVar5 = 0;
      }
      else {
        sVar5 = *(short *)(*plVar3 + 4);
      }
      uVar4 = FUN_1c0004068(local_res8[0],sVar5,0);
      iVar7 = (int)uVar4 * *(int *)(param_1 + 0x28);
    }
    cVar1 = FUN_1c0005734(param_1,0x10,local_res8,'\0');
    local_res8[0] = local_res8[0] & -(uint)(cVar1 != '\0');
    iVar2 = iVar7;
    if (local_res8[0] != 0) {
      uVar6 = uVar6 | 2;
      iVar2 = -iVar7;
      if (iVar7 == -0x80000000) {
        iVar2 = iVar7;
      }
    }
    *(int *)(param_1 + 0x2c) = iVar2;
    cVar1 = FUN_1c0005734(param_1,0xf,local_res8,'\0');
    local_res8[0] = -(uint)(cVar1 != '\0') & local_res8[0];
    bVar8 = local_res8[0] != 0;
    cVar1 = FUN_1c0005734(param_1,8,local_res8,'\0');
    local_res8[0] = -(uint)(cVar1 != '\0') & local_res8[0];
    *(uint *)(param_1 + 0x20) = -(uint)(local_res8[0] != 0) & 8 | uVar6 | -(uint)bVar8 & 4;
    cVar1 = FUN_1c0005734(param_1,0x11,local_res8,'\0');
    if (((*(char *)(param_1 + 0x11) == '\0') && (cVar1 != '\0')) && (*(int *)(param_1 + 0x28) != 0))
    {
      plVar3 = (longlong *)FUN_1c00055b4(param_1,0x11);
      if (plVar3 == (longlong *)0x0) {
        sVar5 = 0;
      }
      else {
        sVar5 = *(short *)(*plVar3 + 4);
      }
      uVar4 = FUN_1c0004068(local_res8[0],sVar5,-2);
      local_res8[0] = (uint)((int)((uVar4 & 0xffffffff) / 100) * *(int *)(param_1 + 0x28)) / 0xe10;
    }
    uVar6 = 0xffffffff;
    if (cVar1 != '\0') {
      uVar6 = local_res8[0];
    }
    *(uint *)(param_1 + 0x24) = uVar6;
  }
  return 0;
}



ushort * FUN_1c00053cc(longlong param_1,int param_2)

{
  undefined2 uVar1;
  undefined2 uVar2;
  longlong lVar3;
  short sVar4;
  short sVar5;
  uint uVar6;
  short *psVar7;
  undefined2 *puVar8;
  longlong *plVar9;
  undefined8 *puVar10;
  undefined8 uVar11;
  ushort *puVar12;
  ushort *puVar13;
  undefined4 local_res18 [2];
  
  puVar10 = (undefined8 *)0x0;
  puVar12 = (ushort *)0x0;
  puVar13 = (ushort *)0x0;
  psVar7 = (short *)FUN_1c0001720(0x18);
  sVar5 = DAT_1c0007016;
  sVar4 = DAT_1c0007014;
  if (psVar7 == (short *)0x0) {
    psVar7 = (short *)0x0;
  }
  else {
    psVar7[4] = 0;
    psVar7[5] = 0;
    psVar7[6] = 0;
    psVar7[7] = 0;
    psVar7[8] = 0;
    psVar7[9] = 0;
    psVar7[10] = 0;
    psVar7[0xb] = 0;
    *psVar7 = sVar4;
    psVar7[1] = sVar5;
  }
  if (psVar7 != (short *)0x0) {
    puVar8 = (undefined2 *)FUN_1c0001720(0x18);
    uVar2 = DAT_1c000701a;
    uVar1 = DAT_1c0007018;
    if (puVar8 == (undefined2 *)0x0) {
      puVar8 = (undefined2 *)0x0;
    }
    else {
      *(undefined8 *)(puVar8 + 4) = 0;
      *(undefined8 *)(puVar8 + 8) = 0;
      *puVar8 = uVar1;
      puVar8[1] = uVar2;
    }
    *(undefined2 **)(psVar7 + 8) = puVar8;
    if (puVar8 != (undefined2 *)0x0) {
      puVar8 = (undefined2 *)FUN_1c0001720(0x18);
      if (puVar8 == (undefined2 *)0x0) {
        puVar8 = (undefined2 *)0x0;
      }
      else {
        uVar1 = (&DAT_1c0007012)[(longlong)param_2 * 2];
        uVar2 = (&DAT_1c0007010)[(longlong)param_2 * 2];
        *(undefined8 *)(puVar8 + 4) = 0;
        *(undefined8 *)(puVar8 + 8) = 0;
        *puVar8 = uVar2;
        puVar8[1] = uVar1;
      }
      *(undefined2 **)(*(longlong *)(psVar7 + 8) + 0x10) = puVar8;
      if (*(longlong *)(*(longlong *)(psVar7 + 8) + 0x10) != 0) {
        plVar9 = (longlong *)FUN_1c0002c44(*(longlong *)(param_1 + 8),psVar7);
        if (plVar9 != (longlong *)0x0) {
          puVar10 = (undefined8 *)ExAllocatePoolWithTag(0x200,0x100,0x48746142);
          puVar12 = puVar13;
          if (puVar10 != (undefined8 *)0x0) {
            uVar11 = FUN_1c0003970(plVar9);
            if ((char)uVar11 != '\0') {
              local_res18[0] = *(undefined4 *)(plVar9 + 4);
              uVar6 = FUN_1c00040b4(*(undefined8 *)(plVar9[5] + 0x10),0xb01e2,local_res18,4,puVar10,
                                    0x100,plVar9[5]);
              if (-1 < (int)uVar6) {
                puVar13 = (ushort *)FUN_1c0001720(0x18);
                if (puVar13 != (ushort *)0x0) {
                  puVar12 = FUN_1c000174c(puVar13,puVar10);
                }
              }
            }
          }
        }
      }
    }
    lVar3 = *(longlong *)(psVar7 + 8);
    psVar7[8] = 0;
    psVar7[9] = 0;
    psVar7[10] = 0;
    psVar7[0xb] = 0;
    if (lVar3 != 0) {
      FUN_1c000392c(lVar3);
    }
    ExFreePoolWithTag(psVar7,0);
    if (puVar10 != (undefined8 *)0x0) {
      ExFreePoolWithTag(puVar10,0);
    }
  }
  return puVar12;
}



longlong FUN_1c00055b4(longlong param_1,uint param_2)

{
  undefined2 uVar1;
  undefined2 uVar2;
  longlong lVar3;
  short sVar4;
  short sVar5;
  short *psVar6;
  undefined2 *puVar7;
  undefined2 *puVar8;
  longlong lVar9;
  
  lVar9 = 0;
  psVar6 = (short *)FUN_1c0001720(0x18);
  sVar5 = DAT_1c0007016;
  sVar4 = DAT_1c0007014;
  if (psVar6 == (short *)0x0) {
    psVar6 = (short *)0x0;
  }
  else {
    psVar6[4] = 0;
    psVar6[5] = 0;
    psVar6[6] = 0;
    psVar6[7] = 0;
    psVar6[8] = 0;
    psVar6[9] = 0;
    psVar6[10] = 0;
    psVar6[0xb] = 0;
    *psVar6 = sVar4;
    psVar6[1] = sVar5;
  }
  if (psVar6 == (short *)0x0) {
    return 0;
  }
  puVar7 = (undefined2 *)FUN_1c0001720(0x18);
  uVar2 = DAT_1c000701a;
  uVar1 = DAT_1c0007018;
  if (puVar7 == (undefined2 *)0x0) {
    puVar7 = (undefined2 *)0x0;
  }
  else {
    *(undefined8 *)(puVar7 + 4) = 0;
    *(undefined8 *)(puVar7 + 8) = 0;
    *puVar7 = uVar1;
    puVar7[1] = uVar2;
  }
  *(undefined2 **)(psVar6 + 8) = puVar7;
  if (puVar7 != (undefined2 *)0x0) {
    puVar8 = puVar7;
    if ((param_2 < 0x1c) && ((0x801c010U >> (param_2 & 0x1f) & 1) != 0)) {
      puVar8 = (undefined2 *)FUN_1c0001720(0x18);
      uVar2 = DAT_1c0007012;
      uVar1 = DAT_1c0007010;
      if (puVar8 == (undefined2 *)0x0) {
        puVar8 = (undefined2 *)0x0;
      }
      else {
        *(undefined8 *)(puVar8 + 4) = 0;
        *(undefined8 *)(puVar8 + 8) = 0;
        *puVar8 = uVar1;
        puVar8[1] = uVar2;
      }
      *(undefined2 **)(puVar7 + 8) = puVar8;
      if (puVar8 == (undefined2 *)0x0) goto LAB_1c00056eb;
    }
    puVar7 = (undefined2 *)FUN_1c0001720(0x18);
    if (puVar7 == (undefined2 *)0x0) {
      puVar7 = (undefined2 *)0x0;
    }
    else {
      uVar1 = (&DAT_1c0007012)[(longlong)(int)param_2 * 2];
      uVar2 = (&DAT_1c0007010)[(longlong)(int)param_2 * 2];
      *(undefined8 *)(puVar7 + 4) = 0;
      *(undefined8 *)(puVar7 + 8) = 0;
      *puVar7 = uVar2;
      puVar7[1] = uVar1;
    }
    *(undefined2 **)(puVar8 + 8) = puVar7;
    if (puVar7 != (undefined2 *)0x0) {
      lVar9 = FUN_1c0002c44(*(longlong *)(param_1 + 8),psVar6);
    }
  }
LAB_1c00056eb:
  lVar3 = *(longlong *)(psVar6 + 8);
  psVar6[8] = 0;
  psVar6[9] = 0;
  psVar6[10] = 0;
  psVar6[0xb] = 0;
  if (lVar3 != 0) {
    FUN_1c000392c(lVar3);
  }
  ExFreePoolWithTag(psVar6,0);
  return lVar9;
}



char FUN_1c0005734(longlong param_1,uint param_2,undefined4 *param_3,char param_4)

{
  undefined2 uVar1;
  undefined2 uVar2;
  longlong lVar3;
  short sVar4;
  short sVar5;
  char cVar6;
  short *psVar7;
  undefined2 *puVar8;
  undefined2 *puVar9;
  longlong *plVar10;
  undefined8 uVar11;
  
  cVar6 = '\0';
  psVar7 = (short *)FUN_1c0001720(0x18);
  sVar5 = DAT_1c0007016;
  sVar4 = DAT_1c0007014;
  if (psVar7 == (short *)0x0) {
    psVar7 = (short *)0x0;
  }
  else {
    psVar7[4] = 0;
    psVar7[5] = 0;
    psVar7[6] = 0;
    psVar7[7] = 0;
    psVar7[8] = 0;
    psVar7[9] = 0;
    psVar7[10] = 0;
    psVar7[0xb] = 0;
    *psVar7 = sVar4;
    psVar7[1] = sVar5;
  }
  if (psVar7 == (short *)0x0) {
    return '\0';
  }
  puVar8 = (undefined2 *)FUN_1c0001720(0x18);
  uVar2 = DAT_1c000701a;
  uVar1 = DAT_1c0007018;
  if (puVar8 == (undefined2 *)0x0) {
    puVar8 = (undefined2 *)0x0;
  }
  else {
    *(undefined8 *)(puVar8 + 4) = 0;
    *(undefined8 *)(puVar8 + 8) = 0;
    *puVar8 = uVar1;
    puVar8[1] = uVar2;
  }
  *(undefined2 **)(psVar7 + 8) = puVar8;
  if (puVar8 != (undefined2 *)0x0) {
    puVar9 = puVar8;
    if ((param_2 < 0x1c) && ((0x8018110U >> (param_2 & 0x1f) & 1) != 0)) {
      puVar9 = (undefined2 *)FUN_1c0001720(0x18);
      uVar2 = DAT_1c0007012;
      uVar1 = DAT_1c0007010;
      if (puVar9 == (undefined2 *)0x0) {
        puVar9 = (undefined2 *)0x0;
      }
      else {
        *(undefined8 *)(puVar9 + 4) = 0;
        *(undefined8 *)(puVar9 + 8) = 0;
        *puVar9 = uVar1;
        puVar9[1] = uVar2;
      }
      *(undefined2 **)(puVar8 + 8) = puVar9;
      if (puVar9 == (undefined2 *)0x0) goto LAB_1c00058b3;
    }
    puVar8 = (undefined2 *)FUN_1c0001720(0x18);
    if (puVar8 == (undefined2 *)0x0) {
      puVar8 = (undefined2 *)0x0;
    }
    else {
      uVar1 = (&DAT_1c0007012)[(longlong)(int)param_2 * 2];
      uVar2 = (&DAT_1c0007010)[(longlong)(int)param_2 * 2];
      *(undefined8 *)(puVar8 + 4) = 0;
      *(undefined8 *)(puVar8 + 8) = 0;
      *puVar8 = uVar2;
      puVar8[1] = uVar1;
    }
    *(undefined2 **)(puVar9 + 8) = puVar8;
    if ((puVar8 != (undefined2 *)0x0) &&
       (plVar10 = (longlong *)FUN_1c0002c44(*(longlong *)(param_1 + 8),psVar7),
       plVar10 != (longlong *)0x0)) {
      if (param_4 == '\0') {
        uVar11 = FUN_1c0003970(plVar10);
        cVar6 = (char)uVar11;
        if (cVar6 != '\0') {
          *param_3 = *(undefined4 *)(plVar10 + 4);
        }
      }
      else {
        cVar6 = FUN_1c0003e40(plVar10,*param_3);
      }
    }
  }
LAB_1c00058b3:
  lVar3 = *(longlong *)(psVar7 + 8);
  psVar7[8] = 0;
  psVar7[9] = 0;
  psVar7[10] = 0;
  psVar7[0xb] = 0;
  if (lVar3 != 0) {
    FUN_1c000392c(lVar3);
  }
  ExFreePoolWithTag(psVar7,0);
  return cVar6;
}



void FUN_1c0005910(longlong param_1)

{
  if ((param_1 == DAT_1c0007000) && ((short)((ulonglong)param_1 >> 0x30) == 0)) {
    return;
  }
  FUN_1c0005940();
  return;
}



void FUN_1c0005940(void)

{
  code *pcVar1;
  
  pcVar1 = (code *)swi(0x29);
  (*pcVar1)(2);
  pcVar1 = (code *)swi(3);
  (*pcVar1)();
  return;
}



// Library Function - Single Match
//  __GSHandlerCheck
// 
// Library: Visual Studio 2019 Release

undefined8
__GSHandlerCheck(undefined8 param_1,ulonglong param_2,undefined8 param_3,longlong param_4)

{
  __GSHandlerCheckCommon(param_2,param_4,*(uint **)(param_4 + 0x38));
  return 1;
}



// Library Function - Single Match
//  __GSHandlerCheckCommon
// 
// Library: Visual Studio 2019 Release

void __GSHandlerCheckCommon(ulonglong param_1,longlong param_2,uint *param_3)

{
  byte bVar1;
  ulonglong uVar2;
  
  uVar2 = param_1;
  if ((*param_3 & 4) != 0) {
    uVar2 = (longlong)(int)param_3[1] + param_1 & (longlong)(int)-param_3[2];
  }
  bVar1 = *(byte *)((ulonglong)*(uint *)(*(longlong *)(param_2 + 0x10) + 8) + 3 +
                   *(longlong *)(param_2 + 8));
  if ((bVar1 & 0xf) != 0) {
    param_1 = param_1 + (bVar1 & 0xfffffff0);
  }
  FUN_1c0005910(param_1 ^ *(ulonglong *)((longlong)(int)(*param_3 & 0xfffffff8) + uVar2));
  return;
}



// WARNING: This is an inlined function

void _guard_dispatch_icall(void)

{
  code *UNRECOVERED_JUMPTABLE;
  
                    // WARNING: Could not recover jumptable at 0x0001c0005a00. Too many branches
                    // WARNING: Treating indirect jump as call
  (*UNRECOVERED_JUMPTABLE)();
  return;
}



void FUN_1c0005a40(undefined8 *param_1,undefined8 *param_2,ulonglong param_3)

{
  undefined4 *puVar1;
  undefined *puVar2;
  undefined8 uVar3;
  undefined8 uVar4;
  undefined8 uVar5;
  undefined8 uVar6;
  undefined8 uVar7;
  undefined8 uVar8;
  undefined *puVar9;
  undefined8 *puVar10;
  undefined8 *puVar11;
  undefined4 *puVar12;
  undefined4 *puVar13;
  undefined4 *puVar14;
  longlong lVar15;
  ulonglong uVar16;
  ulonglong uVar17;
  undefined4 uVar18;
  undefined4 uVar19;
  undefined4 uVar20;
  undefined4 uVar21;
  undefined4 uVar22;
  undefined4 uVar23;
  undefined4 uVar24;
  undefined4 uVar25;
  
  if (param_3 < 8) {
    if (param_3 != 0) {
      puVar10 = param_1;
      if (param_2 < param_1) {
        puVar9 = (undefined *)((longlong)param_1 + param_3);
        do {
          puVar2 = puVar9 + ((longlong)param_2 - (longlong)param_1) + -1;
          puVar9 = puVar9 + -1;
          param_3 = param_3 - 1;
          *puVar9 = *puVar2;
        } while (param_3 != 0);
        return;
      }
      do {
        param_3 = param_3 - 1;
        *(undefined *)puVar10 =
             *(undefined *)((longlong)puVar10 + ((longlong)param_2 - (longlong)param_1));
        puVar10 = (undefined8 *)((longlong)puVar10 + 1);
      } while (param_3 != 0);
    }
    return;
  }
  if (param_3 < 0x11) {
    uVar3 = *(undefined8 *)((longlong)param_2 + (param_3 - 8));
    *param_1 = *param_2;
    *(undefined8 *)((longlong)param_1 + (param_3 - 8)) = uVar3;
    return;
  }
  if (param_3 < 0x21) {
    uVar3 = param_2[1];
    puVar10 = (undefined8 *)((longlong)param_2 + (param_3 - 0x10));
    uVar4 = *puVar10;
    uVar5 = puVar10[1];
    *param_1 = *param_2;
    param_1[1] = uVar3;
    puVar10 = (undefined8 *)((longlong)param_1 + (param_3 - 0x10));
    *puVar10 = uVar4;
    puVar10[1] = uVar5;
    return;
  }
  lVar15 = (longlong)param_2 - (longlong)param_1;
  if ((param_2 < param_1) && (param_1 < (undefined8 *)((longlong)param_2 + param_3))) {
    puVar14 = (undefined4 *)((longlong)param_1 + lVar15 + (param_3 - 0x10));
    uVar18 = puVar14[1];
    uVar20 = puVar14[2];
    uVar22 = puVar14[3];
    puVar12 = (undefined4 *)((longlong)param_1 + (param_3 - 0x10));
    uVar16 = param_3 - 0x10;
    puVar13 = puVar12;
    uVar19 = *puVar14;
    uVar21 = uVar18;
    uVar23 = uVar20;
    uVar25 = uVar22;
    if (((ulonglong)puVar12 & 0xf) != 0) {
      puVar13 = (undefined4 *)((ulonglong)puVar12 & 0xfffffffffffffff0);
      puVar1 = (undefined4 *)((longlong)puVar13 + lVar15);
      uVar19 = *puVar1;
      uVar21 = puVar1[1];
      uVar23 = puVar1[2];
      uVar25 = puVar1[3];
      *puVar12 = *puVar14;
      *(undefined4 *)((longlong)param_1 + (param_3 - 0xc)) = uVar18;
      *(undefined4 *)((longlong)param_1 + (param_3 - 8)) = uVar20;
      *(undefined4 *)((longlong)param_1 + (param_3 - 4)) = uVar22;
      uVar16 = (longlong)puVar13 - (longlong)param_1;
    }
    uVar17 = uVar16 >> 6;
    if (uVar17 != 0) {
      uVar16 = uVar16 & 0x3f;
      puVar14 = puVar13;
      uVar18 = uVar19;
      uVar20 = uVar21;
      uVar22 = uVar23;
      uVar24 = uVar25;
      do {
        puVar10 = (undefined8 *)((longlong)puVar14 + lVar15 + -0x10);
        uVar3 = *puVar10;
        uVar4 = puVar10[1];
        puVar10 = (undefined8 *)((longlong)puVar14 + lVar15 + -0x20);
        uVar5 = *puVar10;
        uVar6 = puVar10[1];
        puVar10 = (undefined8 *)((longlong)puVar14 + lVar15 + -0x30);
        uVar7 = *puVar10;
        uVar8 = puVar10[1];
        puVar13 = (undefined4 *)((longlong)puVar14 + lVar15 + -0x40);
        uVar19 = *puVar13;
        uVar21 = puVar13[1];
        uVar23 = puVar13[2];
        uVar25 = puVar13[3];
        *puVar14 = uVar18;
        puVar14[1] = uVar20;
        puVar14[2] = uVar22;
        puVar14[3] = uVar24;
        puVar13 = puVar14 + -0x10;
        uVar17 = uVar17 - 1;
        *(undefined8 *)(puVar14 + -4) = uVar3;
        *(undefined8 *)(puVar14 + -2) = uVar4;
        *(undefined8 *)(puVar14 + -8) = uVar5;
        *(undefined8 *)(puVar14 + -6) = uVar6;
        *(undefined8 *)(puVar14 + -0xc) = uVar7;
        *(undefined8 *)(puVar14 + -10) = uVar8;
        puVar14 = puVar13;
        uVar18 = uVar19;
        uVar20 = uVar21;
        uVar22 = uVar23;
        uVar24 = uVar25;
      } while (uVar17 != 0);
    }
    for (uVar17 = uVar16 >> 4; uVar17 != 0; uVar17 = uVar17 - 1) {
      *puVar13 = uVar19;
      puVar13[1] = uVar21;
      puVar13[2] = uVar23;
      puVar13[3] = uVar25;
      puVar14 = (undefined4 *)((longlong)puVar13 + lVar15 + -0x10);
      uVar19 = *puVar14;
      uVar21 = puVar14[1];
      uVar23 = puVar14[2];
      uVar25 = puVar14[3];
      puVar13 = puVar13 + -4;
    }
    if ((uVar16 & 0xf) != 0) {
      puVar10 = (undefined8 *)((longlong)puVar13 - (uVar16 & 0xf));
      uVar3 = ((undefined8 *)((longlong)puVar10 + lVar15))[1];
      *puVar10 = *(undefined8 *)((longlong)puVar10 + lVar15);
      puVar10[1] = uVar3;
    }
    *puVar13 = uVar19;
    puVar13[1] = uVar21;
    puVar13[2] = uVar23;
    puVar13[3] = uVar25;
    return;
  }
  puVar14 = (undefined4 *)((longlong)param_1 + lVar15);
  uVar18 = puVar14[1];
  uVar20 = puVar14[2];
  uVar22 = puVar14[3];
  puVar10 = param_1 + 2;
  uVar19 = *puVar14;
  uVar21 = uVar18;
  uVar23 = uVar20;
  uVar25 = uVar22;
  if (((ulonglong)puVar10 & 0xf) != 0) {
    puVar13 = (undefined4 *)(((ulonglong)puVar10 & 0xfffffffffffffff0) + lVar15);
    uVar19 = *puVar13;
    uVar21 = puVar13[1];
    uVar23 = puVar13[2];
    uVar25 = puVar13[3];
    *(undefined4 *)param_1 = *puVar14;
    *(undefined4 *)((longlong)param_1 + 4) = uVar18;
    *(undefined4 *)(param_1 + 1) = uVar20;
    *(undefined4 *)((longlong)param_1 + 0xc) = uVar22;
    puVar10 = (undefined8 *)(((ulonglong)puVar10 & 0xfffffffffffffff0) + 0x10);
  }
  uVar16 = (longlong)param_1 + (param_3 - (longlong)puVar10);
  uVar17 = uVar16 >> 6;
  if (uVar17 != 0) {
    if (uVar17 < 0x1001) {
      uVar16 = uVar16 & 0x3f;
      puVar11 = puVar10;
      uVar18 = uVar19;
      uVar20 = uVar21;
      uVar22 = uVar23;
      uVar24 = uVar25;
      do {
        uVar3 = *(undefined8 *)((longlong)puVar11 + lVar15);
        uVar4 = ((undefined8 *)((longlong)puVar11 + lVar15))[1];
        puVar10 = (undefined8 *)((longlong)puVar11 + lVar15 + 0x10);
        uVar5 = *puVar10;
        uVar6 = puVar10[1];
        puVar10 = (undefined8 *)((longlong)puVar11 + lVar15 + 0x20);
        uVar7 = *puVar10;
        uVar8 = puVar10[1];
        puVar14 = (undefined4 *)((longlong)puVar11 + lVar15 + 0x30);
        uVar19 = *puVar14;
        uVar21 = puVar14[1];
        uVar23 = puVar14[2];
        uVar25 = puVar14[3];
        *(undefined4 *)(puVar11 + -2) = uVar18;
        *(undefined4 *)((longlong)puVar11 + -0xc) = uVar20;
        *(undefined4 *)(puVar11 + -1) = uVar22;
        *(undefined4 *)((longlong)puVar11 + -4) = uVar24;
        puVar10 = puVar11 + 8;
        uVar17 = uVar17 - 1;
        *puVar11 = uVar3;
        puVar11[1] = uVar4;
        puVar11[2] = uVar5;
        puVar11[3] = uVar6;
        puVar11[4] = uVar7;
        puVar11[5] = uVar8;
        puVar11 = puVar10;
        uVar18 = uVar19;
        uVar20 = uVar21;
        uVar22 = uVar23;
        uVar24 = uVar25;
      } while (uVar17 != 0);
    }
    else {
      uVar17 = uVar16 >> 6;
      uVar16 = uVar16 & 0x3f;
      puVar11 = puVar10;
      uVar18 = uVar19;
      uVar20 = uVar21;
      uVar22 = uVar23;
      uVar24 = uVar25;
      do {
        uVar3 = *(undefined8 *)((longlong)puVar11 + lVar15);
        uVar4 = ((undefined8 *)((longlong)puVar11 + lVar15))[1];
        puVar10 = (undefined8 *)((longlong)puVar11 + lVar15 + 0x10);
        uVar5 = *puVar10;
        uVar6 = puVar10[1];
        puVar10 = (undefined8 *)((longlong)puVar11 + lVar15 + 0x20);
        uVar7 = *puVar10;
        uVar8 = puVar10[1];
        puVar14 = (undefined4 *)((longlong)puVar11 + lVar15 + 0x30);
        uVar19 = *puVar14;
        uVar21 = puVar14[1];
        uVar23 = puVar14[2];
        uVar25 = puVar14[3];
        *(undefined4 *)(puVar11 + -2) = uVar18;
        *(undefined4 *)((longlong)puVar11 + -0xc) = uVar20;
        *(undefined4 *)(puVar11 + -1) = uVar22;
        *(undefined4 *)((longlong)puVar11 + -4) = uVar24;
        puVar10 = puVar11 + 8;
        uVar17 = uVar17 - 1;
        *puVar11 = uVar3;
        puVar11[1] = uVar4;
        puVar11[2] = uVar5;
        puVar11[3] = uVar6;
        puVar11[4] = uVar7;
        puVar11[5] = uVar8;
        puVar11 = puVar10;
        uVar18 = uVar19;
        uVar20 = uVar21;
        uVar22 = uVar23;
        uVar24 = uVar25;
      } while (uVar17 != 0);
    }
  }
  for (uVar17 = uVar16 >> 4; uVar17 != 0; uVar17 = uVar17 - 1) {
    *(undefined4 *)(puVar10 + -2) = uVar19;
    *(undefined4 *)((longlong)puVar10 + -0xc) = uVar21;
    *(undefined4 *)(puVar10 + -1) = uVar23;
    *(undefined4 *)((longlong)puVar10 + -4) = uVar25;
    puVar14 = (undefined4 *)((longlong)puVar10 + lVar15);
    uVar19 = *puVar14;
    uVar21 = puVar14[1];
    uVar23 = puVar14[2];
    uVar25 = puVar14[3];
    puVar10 = puVar10 + 2;
  }
  if ((uVar16 & 0xf) != 0) {
    puVar11 = (undefined8 *)((longlong)puVar10 + ((uVar16 & 0xf) - 0x10));
    uVar3 = ((undefined8 *)((longlong)puVar11 + lVar15))[1];
    *puVar11 = *(undefined8 *)((longlong)puVar11 + lVar15);
    puVar11[1] = uVar3;
  }
  *(undefined4 *)(puVar10 + -2) = uVar19;
  *(undefined4 *)((longlong)puVar10 + -0xc) = uVar21;
  *(undefined4 *)(puVar10 + -1) = uVar23;
  *(undefined4 *)((longlong)puVar10 + -4) = uVar25;
  return;
}



// Library Function - Single Match
//  memset
// 
// Library: Visual Studio 2019 Release

void * __cdecl memset(void *_Dst,int _Val,size_t _Size)

{
  longlong *plVar1;
  longlong *plVar2;
  longlong lVar3;
  ulonglong uVar4;
  ulonglong uVar5;
  
  if (_Size < 8) {
    for (uVar4 = _Size & 7; uVar4 != 0; uVar4 = uVar4 - 1) {
      *(char *)((longlong)_Dst + (uVar4 - 1)) = (char)_Val;
    }
    return _Dst;
  }
  lVar3 = ((ulonglong)(uint)_Val & 0xff) * 0x101010101010101;
  if (0x4e < _Size) {
    *(longlong *)_Dst = lVar3;
    *(longlong *)((longlong)_Dst + 8) = lVar3;
    plVar1 = (longlong *)((longlong)_Dst + 0x10U & 0xfffffffffffffff0);
    uVar4 = (longlong)_Dst + (_Size - (longlong)plVar1);
    uVar5 = uVar4 >> 7;
    plVar2 = plVar1;
    if (uVar5 != 0) {
      do {
        *plVar2 = lVar3;
        plVar2[1] = lVar3;
        plVar2[2] = lVar3;
        plVar2[3] = lVar3;
        plVar1 = plVar2 + 0x10;
        plVar2[4] = lVar3;
        plVar2[5] = lVar3;
        plVar2[6] = lVar3;
        plVar2[7] = lVar3;
        uVar5 = uVar5 - 1;
        plVar2[8] = lVar3;
        plVar2[9] = lVar3;
        plVar2[10] = lVar3;
        plVar2[0xb] = lVar3;
        plVar2[0xc] = lVar3;
        plVar2[0xd] = lVar3;
        plVar2[0xe] = lVar3;
        plVar2[0xf] = lVar3;
        plVar2 = plVar1;
      } while (uVar5 != 0);
      uVar4 = uVar4 & 0x7f;
    }
    for (uVar5 = uVar4 >> 4; uVar5 != 0; uVar5 = uVar5 - 1) {
      *plVar1 = lVar3;
      plVar1[1] = lVar3;
      plVar1 = plVar1 + 2;
    }
    if ((uVar4 & 0xf) != 0) {
      plVar1 = (longlong *)((longlong)plVar1 + ((uVar4 & 0xf) - 0x10));
      *plVar1 = lVar3;
      plVar1[1] = lVar3;
    }
    return _Dst;
  }
  uVar4 = _Size & 0xfffffffffffffff8;
  do {
    *(longlong *)((longlong)_Dst + (uVar4 - 8)) = lVar3;
    uVar4 = uVar4 - 8;
  } while (uVar4 != 0);
  if ((_Size & 7) != 0) {
    *(longlong *)((longlong)_Dst + (_Size & 7) + ((_Size & 0xfffffffffffffff8) - 8)) = lVar3;
  }
  return _Dst;
}



undefined8 FUN_1c000a008(longlong param_1)

{
  *(code **)(param_1 + 0x70) = FUN_1c0001240;
  *(code **)(param_1 + 0x80) = FUN_1c0001300;
  *(code **)(param_1 + 0xe0) = FUN_1c0001950;
  *(code **)(param_1 + 0x120) = FUN_1c0001660;
  *(code **)(param_1 + 0x148) = FUN_1c0001350;
  *(code **)(param_1 + 0x128) = FUN_1c0001300;
  *(code **)(param_1 + 0x68) = _guard_check_icall;
  *(code **)(*(longlong *)(param_1 + 0x30) + 8) = FUN_1c00010a0;
  return 0;
}



void entry(longlong param_1)

{
  FUN_1c000a0b4();
  FUN_1c000a008(param_1);
  return;
}



// WARNING: Control flow encountered bad instruction data
// WARNING: Globals starting with '_' overlap smaller symbols at the same address

void FUN_1c000a0b4(void)

{
  code *pcVar1;
  char cVar2;
  char *pcVar3;
  
  if ((DAT_1c0007000 != 0) && (DAT_1c0007000 != 0x2b992ddfa232)) {
    _LAB_1c0007008 = ~DAT_1c0007000;
    return;
  }
  pcVar1 = (code *)swi(0x29);
  pcVar3 = (char *)(*pcVar1)(6);
  cVar2 = (char)pcVar3;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
  *pcVar3 = *pcVar3 + cVar2;
                    // WARNING: Bad instruction - Truncating control flow here
  halt_baddata();
}
``