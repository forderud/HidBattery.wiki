
![image](https://github.com/user-attachments/assets/de75b6cb-2820-4cf1-9822-f8e58bd88e89)

## Ghidra setup
Resources:
* [Ghidra](https://github.com/NationalSecurityAgency/ghidra/releases) download
* JDK: ??
* Windows data types: https://github.com/0x6d696368/ghidra-data/tree/master/typeinfo
* https://github.com/Cisco-Talos/Windows-drivers-GDT-file (untested)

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
typedef unsigned long    ulong;
typedef unsigned long long    ulonglong;
typedef unsigned char    undefined1;
typedef unsigned short    undefined2;
typedef unsigned int    undefined4;
typedef unsigned long long    undefined8;
typedef unsigned short    ushort;
typedef unsigned short    wchar16;
typedef short    wchar_t;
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

typedef struct _DEVICE_OBJECT _DEVICE_OBJECT, *P_DEVICE_OBJECT;

typedef struct _IRP _IRP, *P_IRP;

typedef void (DRIVER_CANCEL)(struct _DEVICE_OBJECT *, struct _IRP *);

typedef short CSHORT;

typedef ushort USHORT;

typedef long LONG;

typedef struct _DRIVER_OBJECT _DRIVER_OBJECT, *P_DRIVER_OBJECT;

typedef struct _IO_TIMER _IO_TIMER, *P_IO_TIMER;

typedef struct _IO_TIMER *PIO_TIMER;

typedef ulong ULONG;

typedef struct _VPB _VPB, *P_VPB;

typedef struct _VPB *PVPB;

typedef void *PVOID;

typedef char CCHAR;

typedef union _union_308 _union_308, *P_union_308;

typedef struct _KDEVICE_QUEUE _KDEVICE_QUEUE, *P_KDEVICE_QUEUE;

typedef struct _KDEVICE_QUEUE KDEVICE_QUEUE;

typedef struct _KDPC _KDPC, *P_KDPC;

typedef struct _KDPC KDPC;

typedef PVOID PSECURITY_DESCRIPTOR;

typedef struct _KEVENT _KEVENT, *P_KEVENT;

typedef struct _KEVENT KEVENT;

typedef struct _DEVOBJ_EXTENSION _DEVOBJ_EXTENSION, *P_DEVOBJ_EXTENSION;

typedef struct _MDL _MDL, *P_MDL;

typedef union _union_487 _union_487, *P_union_487;

typedef struct _LIST_ENTRY _LIST_ENTRY, *P_LIST_ENTRY;

typedef struct _LIST_ENTRY LIST_ENTRY;

typedef struct _IO_STATUS_BLOCK _IO_STATUS_BLOCK, *P_IO_STATUS_BLOCK;

typedef struct _IO_STATUS_BLOCK IO_STATUS_BLOCK;

typedef CCHAR KPROCESSOR_MODE;

typedef uchar UCHAR;

typedef UCHAR BOOLEAN;

typedef char CHAR;

typedef UCHAR KIRQL;

typedef struct _IO_STATUS_BLOCK *PIO_STATUS_BLOCK;

typedef struct _KEVENT *PKEVENT;

typedef union _union_489 _union_489, *P_union_489;

typedef DRIVER_CANCEL *PDRIVER_CANCEL;

typedef union _union_492 _union_492, *P_union_492;

typedef struct _DEVICE_OBJECT *PDEVICE_OBJECT;

typedef struct _DRIVER_EXTENSION _DRIVER_EXTENSION, *P_DRIVER_EXTENSION;

typedef struct _DRIVER_EXTENSION *PDRIVER_EXTENSION;

typedef struct _UNICODE_STRING _UNICODE_STRING, *P_UNICODE_STRING;

typedef struct _UNICODE_STRING UNICODE_STRING;

typedef struct _UNICODE_STRING *PUNICODE_STRING;

typedef struct _FAST_IO_DISPATCH _FAST_IO_DISPATCH, *P_FAST_IO_DISPATCH;

typedef LONG NTSTATUS;

typedef NTSTATUS (DRIVER_INITIALIZE)(struct _DRIVER_OBJECT *, PUNICODE_STRING);

typedef DRIVER_INITIALIZE *PDRIVER_INITIALIZE;

typedef void (DRIVER_STARTIO)(struct _DEVICE_OBJECT *, struct _IRP *);

typedef DRIVER_STARTIO *PDRIVER_STARTIO;

typedef void (DRIVER_UNLOAD)(struct _DRIVER_OBJECT *);

typedef DRIVER_UNLOAD *PDRIVER_UNLOAD;

typedef NTSTATUS (DRIVER_DISPATCH)(struct _DEVICE_OBJECT *, struct _IRP *);

typedef DRIVER_DISPATCH *PDRIVER_DISPATCH;

typedef wchar_t WCHAR;

typedef struct _WAIT_CONTEXT_BLOCK _WAIT_CONTEXT_BLOCK, *P_WAIT_CONTEXT_BLOCK;

typedef struct _WAIT_CONTEXT_BLOCK WAIT_CONTEXT_BLOCK;

typedef ulonglong ULONG_PTR;

typedef ULONG_PTR KSPIN_LOCK;

typedef union _union_145 _union_145, *P_union_145;

typedef void (KDEFERRED_ROUTINE)(struct _KDPC *, PVOID, PVOID, PVOID);

typedef KDEFERRED_ROUTINE *PKDEFERRED_ROUTINE;

typedef struct _DISPATCHER_HEADER _DISPATCHER_HEADER, *P_DISPATCHER_HEADER;

typedef struct _DISPATCHER_HEADER DISPATCHER_HEADER;

typedef struct _EPROCESS _EPROCESS, *P_EPROCESS;

typedef union _union_329 _union_329, *P_union_329;

typedef struct _struct_490 _struct_490, *P_struct_490;

typedef union _LARGE_INTEGER _LARGE_INTEGER, *P_LARGE_INTEGER;

typedef union _LARGE_INTEGER LARGE_INTEGER;

typedef struct _struct_493 _struct_493, *P_struct_493;

typedef struct _KAPC _KAPC, *P_KAPC;

typedef struct _KAPC KAPC;

typedef NTSTATUS (DRIVER_ADD_DEVICE)(struct _DRIVER_OBJECT *, struct _DEVICE_OBJECT *);

typedef DRIVER_ADD_DEVICE *PDRIVER_ADD_DEVICE;

typedef WCHAR *PWSTR;

typedef struct _FILE_OBJECT _FILE_OBJECT, *P_FILE_OBJECT;

typedef union _LARGE_INTEGER *PLARGE_INTEGER;

typedef BOOLEAN (FAST_IO_CHECK_IF_POSSIBLE)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, BOOLEAN, ULONG, BOOLEAN, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_CHECK_IF_POSSIBLE *PFAST_IO_CHECK_IF_POSSIBLE;

typedef BOOLEAN (FAST_IO_READ)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, BOOLEAN, ULONG, PVOID, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_READ *PFAST_IO_READ;

typedef BOOLEAN (FAST_IO_WRITE)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, BOOLEAN, ULONG, PVOID, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_WRITE *PFAST_IO_WRITE;

typedef struct _FILE_BASIC_INFORMATION _FILE_BASIC_INFORMATION, *P_FILE_BASIC_INFORMATION;

typedef struct _FILE_BASIC_INFORMATION *PFILE_BASIC_INFORMATION;

typedef BOOLEAN (FAST_IO_QUERY_BASIC_INFO)(struct _FILE_OBJECT *, BOOLEAN, PFILE_BASIC_INFORMATION, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_QUERY_BASIC_INFO *PFAST_IO_QUERY_BASIC_INFO;

typedef struct _FILE_STANDARD_INFORMATION _FILE_STANDARD_INFORMATION, *P_FILE_STANDARD_INFORMATION;

typedef struct _FILE_STANDARD_INFORMATION *PFILE_STANDARD_INFORMATION;

typedef BOOLEAN (FAST_IO_QUERY_STANDARD_INFO)(struct _FILE_OBJECT *, BOOLEAN, PFILE_STANDARD_INFORMATION, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_QUERY_STANDARD_INFO *PFAST_IO_QUERY_STANDARD_INFO;

typedef struct _EPROCESS *PEPROCESS;

typedef BOOLEAN (FAST_IO_LOCK)(struct _FILE_OBJECT *, PLARGE_INTEGER, PLARGE_INTEGER, PEPROCESS, ULONG, BOOLEAN, BOOLEAN, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_LOCK *PFAST_IO_LOCK;

typedef BOOLEAN (FAST_IO_UNLOCK_SINGLE)(struct _FILE_OBJECT *, PLARGE_INTEGER, PLARGE_INTEGER, PEPROCESS, ULONG, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_UNLOCK_SINGLE *PFAST_IO_UNLOCK_SINGLE;

typedef BOOLEAN (FAST_IO_UNLOCK_ALL)(struct _FILE_OBJECT *, PEPROCESS, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_UNLOCK_ALL *PFAST_IO_UNLOCK_ALL;

typedef BOOLEAN (FAST_IO_UNLOCK_ALL_BY_KEY)(struct _FILE_OBJECT *, PVOID, ULONG, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_UNLOCK_ALL_BY_KEY *PFAST_IO_UNLOCK_ALL_BY_KEY;

typedef BOOLEAN (FAST_IO_DEVICE_CONTROL)(struct _FILE_OBJECT *, BOOLEAN, PVOID, ULONG, PVOID, ULONG, ULONG, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_DEVICE_CONTROL *PFAST_IO_DEVICE_CONTROL;

typedef void (FAST_IO_ACQUIRE_FILE)(struct _FILE_OBJECT *);

typedef FAST_IO_ACQUIRE_FILE *PFAST_IO_ACQUIRE_FILE;

typedef void (FAST_IO_RELEASE_FILE)(struct _FILE_OBJECT *);

typedef FAST_IO_RELEASE_FILE *PFAST_IO_RELEASE_FILE;

typedef void (FAST_IO_DETACH_DEVICE)(struct _DEVICE_OBJECT *, struct _DEVICE_OBJECT *);

typedef FAST_IO_DETACH_DEVICE *PFAST_IO_DETACH_DEVICE;

typedef struct _FILE_NETWORK_OPEN_INFORMATION _FILE_NETWORK_OPEN_INFORMATION, *P_FILE_NETWORK_OPEN_INFORMATION;

typedef BOOLEAN (FAST_IO_QUERY_NETWORK_OPEN_INFO)(struct _FILE_OBJECT *, BOOLEAN, struct _FILE_NETWORK_OPEN_INFORMATION *, struct _IO_STATUS_BLOCK *, struct _DEVICE_OBJECT *);

typedef FAST_IO_QUERY_NETWORK_OPEN_INFO *PFAST_IO_QUERY_NETWORK_OPEN_INFO;

typedef struct _ERESOURCE _ERESOURCE, *P_ERESOURCE;

typedef NTSTATUS (FAST_IO_ACQUIRE_FOR_MOD_WRITE)(struct _FILE_OBJECT *, PLARGE_INTEGER, struct _ERESOURCE **, struct _DEVICE_OBJECT *);

typedef FAST_IO_ACQUIRE_FOR_MOD_WRITE *PFAST_IO_ACQUIRE_FOR_MOD_WRITE;

typedef struct _MDL *PMDL;

typedef BOOLEAN (FAST_IO_MDL_READ)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, ULONG, PMDL *, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_MDL_READ *PFAST_IO_MDL_READ;

typedef BOOLEAN (FAST_IO_MDL_READ_COMPLETE)(struct _FILE_OBJECT *, PMDL, struct _DEVICE_OBJECT *);

typedef FAST_IO_MDL_READ_COMPLETE *PFAST_IO_MDL_READ_COMPLETE;

typedef BOOLEAN (FAST_IO_PREPARE_MDL_WRITE)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, ULONG, PMDL *, PIO_STATUS_BLOCK, struct _DEVICE_OBJECT *);

typedef FAST_IO_PREPARE_MDL_WRITE *PFAST_IO_PREPARE_MDL_WRITE;

typedef BOOLEAN (FAST_IO_MDL_WRITE_COMPLETE)(struct _FILE_OBJECT *, PLARGE_INTEGER, PMDL, struct _DEVICE_OBJECT *);

typedef FAST_IO_MDL_WRITE_COMPLETE *PFAST_IO_MDL_WRITE_COMPLETE;

typedef struct _COMPRESSED_DATA_INFO _COMPRESSED_DATA_INFO, *P_COMPRESSED_DATA_INFO;

typedef BOOLEAN (FAST_IO_READ_COMPRESSED)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, ULONG, PVOID, PMDL *, PIO_STATUS_BLOCK, struct _COMPRESSED_DATA_INFO *, ULONG, struct _DEVICE_OBJECT *);

typedef FAST_IO_READ_COMPRESSED *PFAST_IO_READ_COMPRESSED;

typedef BOOLEAN (FAST_IO_WRITE_COMPRESSED)(struct _FILE_OBJECT *, PLARGE_INTEGER, ULONG, ULONG, PVOID, PMDL *, PIO_STATUS_BLOCK, struct _COMPRESSED_DATA_INFO *, ULONG, struct _DEVICE_OBJECT *);

typedef FAST_IO_WRITE_COMPRESSED *PFAST_IO_WRITE_COMPRESSED;

typedef BOOLEAN (FAST_IO_MDL_READ_COMPLETE_COMPRESSED)(struct _FILE_OBJECT *, PMDL, struct _DEVICE_OBJECT *);

typedef FAST_IO_MDL_READ_COMPLETE_COMPRESSED *PFAST_IO_MDL_READ_COMPLETE_COMPRESSED;

typedef BOOLEAN (FAST_IO_MDL_WRITE_COMPLETE_COMPRESSED)(struct _FILE_OBJECT *, PLARGE_INTEGER, PMDL, struct _DEVICE_OBJECT *);

typedef FAST_IO_MDL_WRITE_COMPLETE_COMPRESSED *PFAST_IO_MDL_WRITE_COMPLETE_COMPRESSED;

typedef struct _FILE_NETWORK_OPEN_INFORMATION *PFILE_NETWORK_OPEN_INFORMATION;

typedef BOOLEAN (FAST_IO_QUERY_OPEN)(struct _IRP *, PFILE_NETWORK_OPEN_INFORMATION, struct _DEVICE_OBJECT *);

typedef FAST_IO_QUERY_OPEN *PFAST_IO_QUERY_OPEN;

typedef NTSTATUS (FAST_IO_RELEASE_FOR_MOD_WRITE)(struct _FILE_OBJECT *, struct _ERESOURCE *, struct _DEVICE_OBJECT *);

typedef FAST_IO_RELEASE_FOR_MOD_WRITE *PFAST_IO_RELEASE_FOR_MOD_WRITE;

typedef NTSTATUS (FAST_IO_ACQUIRE_FOR_CCFLUSH)(struct _FILE_OBJECT *, struct _DEVICE_OBJECT *);

typedef FAST_IO_ACQUIRE_FOR_CCFLUSH *PFAST_IO_ACQUIRE_FOR_CCFLUSH;

typedef NTSTATUS (FAST_IO_RELEASE_FOR_CCFLUSH)(struct _FILE_OBJECT *, struct _DEVICE_OBJECT *);

typedef FAST_IO_RELEASE_FOR_CCFLUSH *PFAST_IO_RELEASE_FOR_CCFLUSH;

typedef struct _KDEVICE_QUEUE_ENTRY _KDEVICE_QUEUE_ENTRY, *P_KDEVICE_QUEUE_ENTRY;

typedef struct _KDEVICE_QUEUE_ENTRY KDEVICE_QUEUE_ENTRY;

typedef enum _IO_ALLOCATION_ACTION {
    KeepObject=1,
    DeallocateObject=2,
    DeallocateObjectKeepRegisters=3
} _IO_ALLOCATION_ACTION;

typedef enum _IO_ALLOCATION_ACTION IO_ALLOCATION_ACTION;

typedef IO_ALLOCATION_ACTION (DRIVER_CONTROL)(struct _DEVICE_OBJECT *, struct _IRP *, PVOID, PVOID);

typedef DRIVER_CONTROL *PDRIVER_CONTROL;

typedef struct _KDPC *PKDPC;

typedef struct _struct_146 _struct_146, *P_struct_146;

typedef union _union_148 _union_148, *P_union_148;

typedef union _union_491 _union_491, *P_union_491;

typedef struct _struct_25 _struct_25, *P_struct_25;

typedef struct _struct_26 _struct_26, *P_struct_26;

typedef longlong LONGLONG;

typedef union _union_494 _union_494, *P_union_494;

typedef struct _ETHREAD _ETHREAD, *P_ETHREAD;

typedef struct _ETHREAD *PETHREAD;

typedef CHAR *PCHAR;

typedef struct _struct_496 _struct_496, *P_struct_496;

typedef struct _KTHREAD _KTHREAD, *P_KTHREAD;

typedef void (*PKNORMAL_ROUTINE)(PVOID, PVOID, PVOID);

typedef void (*PKKERNEL_ROUTINE)(struct _KAPC *, PKNORMAL_ROUTINE *, PVOID *, PVOID *, PVOID *);

typedef void (*PKRUNDOWN_ROUTINE)(struct _KAPC *);

typedef struct _SECTION_OBJECT_POINTERS _SECTION_OBJECT_POINTERS, *P_SECTION_OBJECT_POINTERS;

typedef struct _SECTION_OBJECT_POINTERS *PSECTION_OBJECT_POINTERS;

typedef struct _IO_COMPLETION_CONTEXT _IO_COMPLETION_CONTEXT, *P_IO_COMPLETION_CONTEXT;

typedef struct _IO_COMPLETION_CONTEXT *PIO_COMPLETION_CONTEXT;

typedef struct _OWNER_ENTRY _OWNER_ENTRY, *P_OWNER_ENTRY;

typedef struct _OWNER_ENTRY *POWNER_ENTRY;

typedef short SHORT;

typedef struct _KSEMAPHORE _KSEMAPHORE, *P_KSEMAPHORE;

typedef struct _KSEMAPHORE *PKSEMAPHORE;

typedef struct _OWNER_ENTRY OWNER_ENTRY;

typedef union _union_210 _union_210, *P_union_210;

typedef union anon__struct_146_bitfield_1 anon__struct_146_bitfield_1, *Panon__struct_146_bitfield_1;

typedef struct _struct_149 _struct_149, *P_struct_149;

typedef void (*PIO_APC_ROUTINE)(PVOID, PIO_STATUS_BLOCK, ULONG);

typedef struct _struct_495 _struct_495, *P_struct_495;

typedef union _union_497 _union_497, *P_union_497;

typedef ULONG_PTR ERESOURCE_THREAD;

typedef union _union_207 _union_207, *P_union_207;

typedef longlong LONG64;

typedef union _union_150 _union_150, *P_union_150;

typedef union _union_153 _union_153, *P_union_153;

typedef union _union_156 _union_156, *P_union_156;

typedef struct _IO_STACK_LOCATION _IO_STACK_LOCATION, *P_IO_STACK_LOCATION;

typedef struct _struct_208 _struct_208, *P_struct_208;

typedef union _union_151 _union_151, *P_union_151;

typedef union _union_154 _union_154, *P_union_154;

typedef union _union_157 _union_157, *P_union_157;

typedef union _union_522 _union_522, *P_union_522;

typedef struct _FILE_OBJECT *PFILE_OBJECT;

typedef NTSTATUS (IO_COMPLETION_ROUTINE)(struct _DEVICE_OBJECT *, struct _IRP *, PVOID);

typedef IO_COMPLETION_ROUTINE *PIO_COMPLETION_ROUTINE;

typedef union anon__struct_208_bitfield_1 anon__struct_208_bitfield_1, *Panon__struct_208_bitfield_1;

typedef struct _struct_152 _struct_152, *P_struct_152;

typedef struct _struct_155 _struct_155, *P_struct_155;

typedef struct _struct_158 _struct_158, *P_struct_158;

typedef struct _struct_523 _struct_523, *P_struct_523;

typedef struct _struct_524 _struct_524, *P_struct_524;

typedef struct _struct_525 _struct_525, *P_struct_525;

typedef struct _struct_526 _struct_526, *P_struct_526;

typedef struct _struct_527 _struct_527, *P_struct_527;

typedef struct _struct_528 _struct_528, *P_struct_528;

typedef struct _struct_529 _struct_529, *P_struct_529;

typedef struct _struct_532 _struct_532, *P_struct_532;

typedef struct _struct_533 _struct_533, *P_struct_533;

typedef struct _struct_534 _struct_534, *P_struct_534;

typedef struct _struct_535 _struct_535, *P_struct_535;

typedef struct _struct_536 _struct_536, *P_struct_536;

typedef struct _struct_537 _struct_537, *P_struct_537;

typedef struct _struct_538 _struct_538, *P_struct_538;

typedef struct _struct_539 _struct_539, *P_struct_539;

typedef struct _struct_540 _struct_540, *P_struct_540;

typedef struct _struct_541 _struct_541, *P_struct_541;

typedef struct _struct_542 _struct_542, *P_struct_542;

typedef struct _struct_543 _struct_543, *P_struct_543;

typedef struct _struct_545 _struct_545, *P_struct_545;

typedef struct _struct_547 _struct_547, *P_struct_547;

typedef struct _struct_548 _struct_548, *P_struct_548;

typedef struct _struct_549 _struct_549, *P_struct_549;

typedef struct _struct_550 _struct_550, *P_struct_550;

typedef struct _struct_551 _struct_551, *P_struct_551;

typedef struct _struct_552 _struct_552, *P_struct_552;

typedef struct _struct_553 _struct_553, *P_struct_553;

typedef struct _struct_554 _struct_554, *P_struct_554;

typedef struct _struct_555 _struct_555, *P_struct_555;

typedef struct _struct_556 _struct_556, *P_struct_556;

typedef struct _struct_557 _struct_557, *P_struct_557;

typedef struct _struct_558 _struct_558, *P_struct_558;

typedef struct _struct_559 _struct_559, *P_struct_559;

typedef struct _struct_560 _struct_560, *P_struct_560;

typedef struct _struct_561 _struct_561, *P_struct_561;

typedef struct _struct_562 _struct_562, *P_struct_562;

typedef union anon__struct_152_bitfield_1 anon__struct_152_bitfield_1, *Panon__struct_152_bitfield_1;

typedef union anon__struct_155_bitfield_1 anon__struct_155_bitfield_1, *Panon__struct_155_bitfield_1;

typedef union anon__struct_158_bitfield_1 anon__struct_158_bitfield_1, *Panon__struct_158_bitfield_1;

typedef struct _IO_SECURITY_CONTEXT _IO_SECURITY_CONTEXT, *P_IO_SECURITY_CONTEXT;

typedef struct _IO_SECURITY_CONTEXT *PIO_SECURITY_CONTEXT;

typedef enum _FILE_INFORMATION_CLASS {
    FileDirectoryInformation=1,
    FileFullDirectoryInformation=2,
    FileBothDirectoryInformation=3,
    FileBasicInformation=4,
    FileStandardInformation=5,
    FileInternalInformation=6,
    FileEaInformation=7,
    FileAccessInformation=8,
    FileNameInformation=9,
    FileRenameInformation=10,
    FileLinkInformation=11,
    FileNamesInformation=12,
    FileDispositionInformation=13,
    FilePositionInformation=14,
    FileFullEaInformation=15,
    FileModeInformation=16,
    FileAlignmentInformation=17,
    FileAllInformation=18,
    FileAllocationInformation=19,
    FileEndOfFileInformation=20,
    FileAlternateNameInformation=21,
    FileStreamInformation=22,
    FilePipeInformation=23,
    FilePipeLocalInformation=24,
    FilePipeRemoteInformation=25,
    FileMailslotQueryInformation=26,
    FileMailslotSetInformation=27,
    FileCompressionInformation=28,
    FileObjectIdInformation=29,
    FileCompletionInformation=30,
    FileMoveClusterInformation=31,
    FileQuotaInformation=32,
    FileReparsePointInformation=33,
    FileNetworkOpenInformation=34,
    FileAttributeTagInformation=35,
    FileTrackingInformation=36,
    FileIdBothDirectoryInformation=37,
    FileIdFullDirectoryInformation=38,
    FileValidDataLengthInformation=39,
    FileShortNameInformation=40,
    FileIoCompletionNotificationInformation=41,
    FileIoStatusBlockRangeInformation=42,
    FileIoPriorityHintInformation=43,
    FileSfioReserveInformation=44,
    FileSfioVolumeInformation=45,
    FileHardLinkInformation=46,
    FileProcessIdsUsingFileInformation=47,
    FileNormalizedNameInformation=48,
    FileNetworkPhysicalNameInformation=49,
    FileIdGlobalTxDirectoryInformation=50,
    FileIsRemoteDeviceInformation=51,
    FileAttributeCacheInformation=52,
    FileNumaNodeInformation=53,
    FileStandardLinkInformation=54,
    FileRemoteProtocolInformation=55,
    FileMaximumInformation=56
} _FILE_INFORMATION_CLASS;

typedef enum _FILE_INFORMATION_CLASS FILE_INFORMATION_CLASS;

typedef union _union_530 _union_530, *P_union_530;

typedef enum _FSINFOCLASS {
    FileFsVolumeInformation=1,
    FileFsLabelInformation=2,
    FileFsSizeInformation=3,
    FileFsDeviceInformation=4,
    FileFsAttributeInformation=5,
    FileFsControlInformation=6,
    FileFsFullSizeInformation=7,
    FileFsObjectIdInformation=8,
    FileFsDriverPathInformation=9,
    FileFsVolumeFlagsInformation=10,
    FileFsMaximumInformation=11
} _FSINFOCLASS;

typedef enum _FSINFOCLASS FS_INFORMATION_CLASS;

typedef ULONG SECURITY_INFORMATION;

typedef struct _SCSI_REQUEST_BLOCK _SCSI_REQUEST_BLOCK, *P_SCSI_REQUEST_BLOCK;

typedef PVOID PSID;

typedef struct _FILE_GET_QUOTA_INFORMATION _FILE_GET_QUOTA_INFORMATION, *P_FILE_GET_QUOTA_INFORMATION;

typedef enum _DEVICE_RELATION_TYPE {
    BusRelations=0,
    EjectionRelations=1,
    PowerRelations=2,
    RemovalRelations=3,
    TargetDeviceRelation=4,
    SingleBusRelations=5,
    TransportRelations=6
} _DEVICE_RELATION_TYPE;

typedef enum _DEVICE_RELATION_TYPE DEVICE_RELATION_TYPE;


// WARNING! conflicting data type names: /ntddk_64/GUID - /GUID

typedef struct _INTERFACE _INTERFACE, *P_INTERFACE;

typedef struct _INTERFACE *PINTERFACE;

typedef struct _DEVICE_CAPABILITIES _DEVICE_CAPABILITIES, *P_DEVICE_CAPABILITIES;

typedef struct _DEVICE_CAPABILITIES *PDEVICE_CAPABILITIES;

typedef struct _IO_RESOURCE_REQUIREMENTS_LIST _IO_RESOURCE_REQUIREMENTS_LIST, *P_IO_RESOURCE_REQUIREMENTS_LIST;

typedef struct _IO_RESOURCE_REQUIREMENTS_LIST *PIO_RESOURCE_REQUIREMENTS_LIST;

typedef enum _BUS_QUERY_ID_TYPE {
    BusQueryDeviceID=0,
    BusQueryHardwareIDs=1,
    BusQueryCompatibleIDs=2,
    BusQueryInstanceID=3,
    BusQueryDeviceSerialNumber=4
} _BUS_QUERY_ID_TYPE;

typedef enum _BUS_QUERY_ID_TYPE BUS_QUERY_ID_TYPE;

typedef enum _DEVICE_TEXT_TYPE {
    DeviceTextDescription=0,
    DeviceTextLocationInformation=1
} _DEVICE_TEXT_TYPE;

typedef enum _DEVICE_TEXT_TYPE DEVICE_TEXT_TYPE;

typedef ULONG LCID;

typedef enum _DEVICE_USAGE_NOTIFICATION_TYPE {
    DeviceUsageTypeUndefined=0,
    DeviceUsageTypePaging=1,
    DeviceUsageTypeHibernation=2,
    DeviceUsageTypeDumpFile=3
} _DEVICE_USAGE_NOTIFICATION_TYPE;

typedef enum _DEVICE_USAGE_NOTIFICATION_TYPE DEVICE_USAGE_NOTIFICATION_TYPE;

typedef enum _SYSTEM_POWER_STATE {
    PowerSystemUnspecified=0,
    PowerSystemWorking=1,
    PowerSystemSleeping1=2,
    PowerSystemSleeping2=3,
    PowerSystemSleeping3=4,
    PowerSystemHibernate=5,
    PowerSystemShutdown=6,
    PowerSystemMaximum=7
} _SYSTEM_POWER_STATE;

typedef enum _SYSTEM_POWER_STATE SYSTEM_POWER_STATE;

typedef struct _POWER_SEQUENCE _POWER_SEQUENCE, *P_POWER_SEQUENCE;

typedef struct _POWER_SEQUENCE *PPOWER_SEQUENCE;

typedef enum _POWER_STATE_TYPE {
    SystemPowerState=0,
    DevicePowerState=1
} _POWER_STATE_TYPE;

typedef enum _POWER_STATE_TYPE POWER_STATE_TYPE;

typedef union _POWER_STATE _POWER_STATE, *P_POWER_STATE;

typedef union _POWER_STATE POWER_STATE;

typedef enum enum_227 {
    PowerActionNone=0,
    PowerActionReserved=1,
    PowerActionSleep=2,
    PowerActionHibernate=3,
    PowerActionShutdown=4,
    PowerActionShutdownReset=5,
    PowerActionShutdownOff=6,
    PowerActionWarmEject=7
} enum_227;

typedef enum enum_227 POWER_ACTION;

typedef struct _CM_RESOURCE_LIST _CM_RESOURCE_LIST, *P_CM_RESOURCE_LIST;

typedef struct _CM_RESOURCE_LIST *PCM_RESOURCE_LIST;

typedef struct _SECURITY_QUALITY_OF_SERVICE _SECURITY_QUALITY_OF_SERVICE, *P_SECURITY_QUALITY_OF_SERVICE;

typedef struct _SECURITY_QUALITY_OF_SERVICE *PSECURITY_QUALITY_OF_SERVICE;

typedef struct _ACCESS_STATE _ACCESS_STATE, *P_ACCESS_STATE;

typedef struct _ACCESS_STATE *PACCESS_STATE;

typedef ULONG ACCESS_MASK;

typedef struct _struct_531 _struct_531, *P_struct_531;

typedef PVOID HANDLE;

typedef void (*PINTERFACE_REFERENCE)(PVOID);

typedef void (*PINTERFACE_DEREFERENCE)(PVOID);

typedef union anon__struct_352_bitfield_1 anon__struct_352_bitfield_1, *Panon__struct_352_bitfield_1;

typedef enum _DEVICE_POWER_STATE {
    PowerDeviceUnspecified=0,
    PowerDeviceD0=1,
    PowerDeviceD1=2,
    PowerDeviceD2=3,
    PowerDeviceD3=4,
    PowerDeviceMaximum=5
} _DEVICE_POWER_STATE;

typedef enum _DEVICE_POWER_STATE DEVICE_POWER_STATE;

typedef enum _INTERFACE_TYPE {
    InterfaceTypeUndefined=0,
    Internal=1,
    Isa=2,
    Eisa=3,
    MicroChannel=4,
    TurboChannel=5,
    PCIBus=6,
    VMEBus=7,
    NuBus=8,
    PCMCIABus=9,
    CBus=10,
    MPIBus=11,
    MPSABus=12,
    ProcessorInternal=13,
    InternalPowerBus=14,
    PNPISABus=15,
    PNPBus=16,
    Vmcs=17,
    MaximumInterfaceType=18
} _INTERFACE_TYPE;

typedef enum _INTERFACE_TYPE INTERFACE_TYPE;

typedef struct _IO_RESOURCE_LIST _IO_RESOURCE_LIST, *P_IO_RESOURCE_LIST;

typedef struct _IO_RESOURCE_LIST IO_RESOURCE_LIST;

typedef struct _CM_FULL_RESOURCE_DESCRIPTOR _CM_FULL_RESOURCE_DESCRIPTOR, *P_CM_FULL_RESOURCE_DESCRIPTOR;

typedef struct _CM_FULL_RESOURCE_DESCRIPTOR CM_FULL_RESOURCE_DESCRIPTOR;

typedef enum _SECURITY_IMPERSONATION_LEVEL {
    SecurityAnonymous=0,
    SecurityIdentification=1,
    SecurityImpersonation=2,
    SecurityDelegation=3
} _SECURITY_IMPERSONATION_LEVEL;

typedef enum _SECURITY_IMPERSONATION_LEVEL SECURITY_IMPERSONATION_LEVEL;

typedef BOOLEAN SECURITY_CONTEXT_TRACKING_MODE;

typedef struct _LUID _LUID, *P_LUID;

typedef struct _LUID LUID;

typedef struct _SECURITY_SUBJECT_CONTEXT _SECURITY_SUBJECT_CONTEXT, *P_SECURITY_SUBJECT_CONTEXT;

typedef struct _SECURITY_SUBJECT_CONTEXT SECURITY_SUBJECT_CONTEXT;

typedef union _union_222 _union_222, *P_union_222;

typedef struct _IO_RESOURCE_DESCRIPTOR _IO_RESOURCE_DESCRIPTOR, *P_IO_RESOURCE_DESCRIPTOR;

typedef struct _IO_RESOURCE_DESCRIPTOR IO_RESOURCE_DESCRIPTOR;

typedef struct _CM_PARTIAL_RESOURCE_LIST _CM_PARTIAL_RESOURCE_LIST, *P_CM_PARTIAL_RESOURCE_LIST;

typedef struct _CM_PARTIAL_RESOURCE_LIST CM_PARTIAL_RESOURCE_LIST;

typedef PVOID PACCESS_TOKEN;

typedef struct _INITIAL_PRIVILEGE_SET _INITIAL_PRIVILEGE_SET, *P_INITIAL_PRIVILEGE_SET;

typedef struct _INITIAL_PRIVILEGE_SET INITIAL_PRIVILEGE_SET;

typedef struct _PRIVILEGE_SET _PRIVILEGE_SET, *P_PRIVILEGE_SET;

typedef struct _PRIVILEGE_SET PRIVILEGE_SET;

typedef union _union_472 _union_472, *P_union_472;

typedef struct _CM_PARTIAL_RESOURCE_DESCRIPTOR _CM_PARTIAL_RESOURCE_DESCRIPTOR, *P_CM_PARTIAL_RESOURCE_DESCRIPTOR;

typedef struct _CM_PARTIAL_RESOURCE_DESCRIPTOR CM_PARTIAL_RESOURCE_DESCRIPTOR;

typedef struct _LUID_AND_ATTRIBUTES _LUID_AND_ATTRIBUTES, *P_LUID_AND_ATTRIBUTES;

typedef struct _LUID_AND_ATTRIBUTES LUID_AND_ATTRIBUTES;

typedef struct _struct_473 _struct_473, *P_struct_473;

typedef struct _struct_474 _struct_474, *P_struct_474;

typedef struct _struct_475 _struct_475, *P_struct_475;

typedef struct _struct_476 _struct_476, *P_struct_476;

typedef struct _struct_477 _struct_477, *P_struct_477;

typedef struct _struct_478 _struct_478, *P_struct_478;

typedef struct _struct_479 _struct_479, *P_struct_479;

typedef struct _struct_480 _struct_480, *P_struct_480;

typedef union _union_238 _union_238, *P_union_238;

typedef LARGE_INTEGER PHYSICAL_ADDRESS;

typedef struct _struct_239 _struct_239, *P_struct_239;

typedef struct _struct_240 _struct_240, *P_struct_240;

typedef struct _struct_241 _struct_241, *P_struct_241;

typedef struct _struct_242 _struct_242, *P_struct_242;

typedef struct _struct_243 _struct_243, *P_struct_243;

typedef struct _struct_244 _struct_244, *P_struct_244;

typedef struct _struct_245 _struct_245, *P_struct_245;

typedef struct _struct_246 _struct_246, *P_struct_246;

typedef ULONG_PTR KAFFINITY;

struct _LUID {
    ULONG LowPart;
    LONG HighPart;
};

struct _LUID_AND_ATTRIBUTES {
    LUID Luid;
    ULONG Attributes;
};

struct _PRIVILEGE_SET {
    ULONG PrivilegeCount;
    ULONG Control;
    LUID_AND_ATTRIBUTES Privilege[1];
};

struct _LIST_ENTRY {
    struct _LIST_ENTRY *Flink;
    struct _LIST_ENTRY *Blink;
};

struct _KAPC {
    UCHAR Type;
    UCHAR SpareByte0;
    UCHAR Size;
    UCHAR SpareByte1;
    ULONG SpareLong0;
    struct _KTHREAD *Thread;
    LIST_ENTRY ApcListEntry;
    PKKERNEL_ROUTINE KernelRoutine;
    PKRUNDOWN_ROUTINE RundownRoutine;
    PKNORMAL_ROUTINE NormalRoutine;
    PVOID NormalContext;
    PVOID SystemArgument1;
    PVOID SystemArgument2;
    CCHAR ApcStateIndex;
    KPROCESSOR_MODE ApcMode;
    BOOLEAN Inserted;
};

struct _struct_495 {
    PVOID DriverContext[4];
};

struct _KDEVICE_QUEUE_ENTRY {
    LIST_ENTRY DeviceListEntry;
    ULONG SortKey;
    BOOLEAN Inserted;
};

union _union_494 {
    KDEVICE_QUEUE_ENTRY DeviceQueueEntry;
    struct _struct_495 field1;
};

union _union_497 {
    struct _IO_STACK_LOCATION *CurrentStackLocation;
    ULONG PacketType;
};

struct _struct_496 {
    LIST_ENTRY ListEntry;
    union _union_497 field1_0x10;
};

struct _struct_493 {
    union _union_494 field0_0x0;
    PETHREAD Thread;
    PCHAR AuxiliaryBuffer;
    struct _struct_496 field3_0x30;
    struct _FILE_OBJECT *OriginalFileObject;
};

union _union_492 {
    struct _struct_493 Overlay;
    KAPC Apc;
    PVOID CompletionKey;
};

union _union_491 {
    PIO_APC_ROUTINE UserApcRoutine;
    PVOID IssuingProcess;
};

struct _IO_SECURITY_CONTEXT {
    PSECURITY_QUALITY_OF_SERVICE SecurityQos;
    PACCESS_STATE AccessState;
    ACCESS_MASK DesiredAccess;
    ULONG FullCreateOptions;
};

struct _struct_25 {
    ULONG LowPart;
    LONG HighPart;
};

struct _struct_26 {
    ULONG LowPart;
    LONG HighPart;
};

union _LARGE_INTEGER {
    struct _struct_25 field0;
    struct _struct_26 u;
    LONGLONG QuadPart;
};

struct _FILE_STANDARD_INFORMATION {
    LARGE_INTEGER AllocationSize;
    LARGE_INTEGER EndOfFile;
    ULONG NumberOfLinks;
    BOOLEAN DeletePending;
    BOOLEAN Directory;
};

struct _SECURITY_SUBJECT_CONTEXT {
    PACCESS_TOKEN ClientToken;
    SECURITY_IMPERSONATION_LEVEL ImpersonationLevel;
    PACCESS_TOKEN PrimaryToken;
    PVOID ProcessAuditId;
};

struct _UNICODE_STRING {
    USHORT Length;
    USHORT MaximumLength;
    PWSTR Buffer;
};

struct _INITIAL_PRIVILEGE_SET {
    ULONG PrivilegeCount;
    ULONG Control;
    LUID_AND_ATTRIBUTES Privilege[3];
};

union _union_222 {
    INITIAL_PRIVILEGE_SET InitialPrivilegeSet;
    PRIVILEGE_SET PrivilegeSet;
};

struct _ACCESS_STATE {
    LUID OperationID;
    BOOLEAN SecurityEvaluated;
    BOOLEAN GenerateAudit;
    BOOLEAN GenerateOnClose;
    BOOLEAN PrivilegesAllocated;
    ULONG Flags;
    ACCESS_MASK RemainingDesiredAccess;
    ACCESS_MASK PreviouslyGrantedAccess;
    ACCESS_MASK OriginalDesiredAccess;
    SECURITY_SUBJECT_CONTEXT SubjectSecurityContext;
    PSECURITY_DESCRIPTOR SecurityDescriptor;
    PVOID AuxData;
    union _union_222 Privileges;
    BOOLEAN AuditPrivileges;
    UNICODE_STRING ObjectName;
    UNICODE_STRING ObjectTypeName;
};

struct _struct_556 {
    BOOLEAN InPath;
    BOOLEAN Reserved[3];
    DEVICE_USAGE_NOTIFICATION_TYPE Type;
};

struct _struct_555 {
    DEVICE_TEXT_TYPE DeviceTextType;
    LCID LocaleId;
};

union anon__struct_158_bitfield_1 {
    BOOLEAN ActiveDR7:1; // : bits 0
    BOOLEAN Instrumented:1; // : bits 1
    BOOLEAN Reserved2:4; // : bits 2-5
    BOOLEAN UmsScheduled:1; // : bits 6
    BOOLEAN UmsPrimary:1; // : bits 7
};

struct _struct_158 {
    union anon__struct_158_bitfield_1 field0_0x0;
};

struct _struct_554 {
    BUS_QUERY_ID_TYPE IdType;
};

struct _struct_553 {
    BOOLEAN Lock;
};

union _POWER_STATE {
    SYSTEM_POWER_STATE SystemState;
    DEVICE_POWER_STATE DeviceState;
};

struct _struct_559 {
    ULONG SystemContext;
    POWER_STATE_TYPE Type;
    POWER_STATE State;
    POWER_ACTION ShutdownType;
};

struct _struct_558 {
    PPOWER_SEQUENCE PowerSequence;
};

struct _struct_557 {
    SYSTEM_POWER_STATE PowerState;
};

union anon__struct_152_bitfield_1 {
    UCHAR Absolute:1; // : bits 0
    UCHAR Coalescable:1; // : bits 1
    UCHAR KeepShifting:1; // : bits 2
    UCHAR EncodedTolerableDelay:5; // : bits 3-7
};

struct _struct_152 {
    union anon__struct_152_bitfield_1 field0_0x0;
};

struct _struct_244 {
    ULONG Data[3];
};

struct _struct_239 {
    PHYSICAL_ADDRESS Start;
    ULONG Length;
};

struct _struct_240 {
    PHYSICAL_ADDRESS Start;
    ULONG Length;
};

struct _struct_241 {
    ULONG Level;
    ULONG Vector;
    KAFFINITY Affinity;
};

struct _struct_246 {
    ULONG DataSize;
    ULONG Reserved1;
    ULONG Reserved2;
};

struct _struct_245 {
    ULONG Start;
    ULONG Length;
    ULONG Reserved;
};

struct _struct_242 {
    PHYSICAL_ADDRESS Start;
    ULONG Length;
};

struct _struct_243 {
    ULONG Channel;
    ULONG Port;
    ULONG Reserved1;
};

union _union_238 {
    struct _struct_239 Generic;
    struct _struct_240 Port;
    struct _struct_241 Interrupt;
    struct _struct_242 Memory;
    struct _struct_243 Dma;
    struct _struct_244 DevicePrivate;
    struct _struct_245 BusNumber;
    struct _struct_246 DeviceSpecificData;
};

struct _CM_PARTIAL_RESOURCE_DESCRIPTOR {
    UCHAR Type;
    UCHAR ShareDisposition;
    USHORT Flags;
    union _union_238 u;
};

struct _CM_PARTIAL_RESOURCE_LIST {
    USHORT Version;
    USHORT Revision;
    ULONG Count;
    CM_PARTIAL_RESOURCE_DESCRIPTOR PartialDescriptors[1];
};

struct _struct_552 {
    ULONG WhichSpace;
    PVOID Buffer;
    ULONG Offset;
    ULONG Length;
};

struct _struct_490 {
    union _union_491 field0_0x0;
    PVOID UserApcContext;
};

union _union_489 {
    struct _struct_490 AsynchronousParameters;
    LARGE_INTEGER AllocationSize;
};

struct _struct_525 {
    ULONG Length;
    ULONG Key;
    LARGE_INTEGER ByteOffset;
};

struct _struct_526 {
    ULONG Length;
    PUNICODE_STRING FileName;
    FILE_INFORMATION_CLASS FileInformationClass;
    ULONG FileIndex;
};

struct _struct_528 {
    ULONG Length;
    FILE_INFORMATION_CLASS FileInformationClass;
};

struct _struct_531 {
    BOOLEAN ReplaceIfExists;
    BOOLEAN AdvanceOnly;
};

union _union_530 {
    struct _struct_531 field0;
    ULONG ClusterCount;
    HANDLE DeleteHandle;
};

struct _struct_529 {
    ULONG Length;
    FILE_INFORMATION_CLASS FileInformationClass;
    PFILE_OBJECT FileObject;
    union _union_530 field3_0x10;
};

struct _struct_540 {
    SECURITY_INFORMATION SecurityInformation;
    PSECURITY_DESCRIPTOR SecurityDescriptor;
};

struct _struct_547 {
    ULONG Length;
};

struct _struct_549 {
    GUID *InterfaceType;
    USHORT Size;
    USHORT Version;
    PINTERFACE Interface;
    PVOID InterfaceSpecificData;
};

struct _struct_542 {
    PVPB Vpb;
    PDEVICE_OBJECT DeviceObject;
};

struct _struct_543 {
    struct _SCSI_REQUEST_BLOCK *Srb;
};

struct _struct_545 {
    ULONG Length;
    PSID StartSid;
    struct _FILE_GET_QUOTA_INFORMATION *SidList;
    ULONG SidListLength;
};

struct _struct_536 {
    ULONG OutputBufferLength;
    ULONG InputBufferLength;
    ULONG FsControlCode;
    PVOID Type3InputBuffer;
};

struct _struct_538 {
    ULONG OutputBufferLength;
    ULONG InputBufferLength;
    ULONG IoControlCode;
    PVOID Type3InputBuffer;
};

struct _struct_532 {
    ULONG Length;
    PVOID EaList;
    ULONG EaListLength;
    ULONG EaIndex;
};

struct _struct_533 {
    ULONG Length;
};

struct _struct_539 {
    SECURITY_INFORMATION SecurityInformation;
    ULONG Length;
};

struct _struct_560 {
    PCM_RESOURCE_LIST AllocatedResources;
    PCM_RESOURCE_LIST AllocatedResourcesTranslated;
};

struct _struct_562 {
    PVOID Argument1;
    PVOID Argument2;
    PVOID Argument3;
    PVOID Argument4;
};

struct _struct_550 {
    PDEVICE_CAPABILITIES Capabilities;
};

struct _struct_551 {
    PIO_RESOURCE_REQUIREMENTS_LIST IoResourceRequirementList;
};

struct _struct_524 {
    ULONG Length;
    ULONG Key;
    LARGE_INTEGER ByteOffset;
};

struct _struct_527 {
    ULONG Length;
    ULONG CompletionFilter;
};

struct _struct_541 {
    PVPB Vpb;
    PDEVICE_OBJECT DeviceObject;
};

struct _struct_548 {
    DEVICE_RELATION_TYPE Type;
};

struct _struct_535 {
    ULONG Length;
    FS_INFORMATION_CLASS FsInformationClass;
};

struct _struct_534 {
    ULONG Length;
    FS_INFORMATION_CLASS FsInformationClass;
};

struct _struct_561 {
    ULONG_PTR ProviderId;
    PVOID DataPath;
    ULONG BufferSize;
    PVOID Buffer;
};

struct _struct_523 {
    PIO_SECURITY_CONTEXT SecurityContext;
    ULONG Options;
    USHORT FileAttributes;
    USHORT ShareAccess;
    ULONG EaLength;
};

struct _struct_537 {
    PLARGE_INTEGER Length;
    ULONG Key;
    LARGE_INTEGER ByteOffset;
};

union _union_522 {
    struct _struct_523 Create;
    struct _struct_524 Read;
    struct _struct_525 Write;
    struct _struct_526 QueryDirectory;
    struct _struct_527 NotifyDirectory;
    struct _struct_528 QueryFile;
    struct _struct_529 SetFile;
    struct _struct_532 QueryEa;
    struct _struct_533 SetEa;
    struct _struct_534 QueryVolume;
    struct _struct_535 SetVolume;
    struct _struct_536 FileSystemControl;
    struct _struct_537 LockControl;
    struct _struct_538 DeviceIoControl;
    struct _struct_539 QuerySecurity;
    struct _struct_540 SetSecurity;
    struct _struct_541 MountVolume;
    struct _struct_542 VerifyVolume;
    struct _struct_543 Scsi;
    struct _struct_545 QueryQuota;
    struct _struct_547 SetQuota;
    struct _struct_548 QueryDeviceRelations;
    struct _struct_549 QueryInterface;
    struct _struct_550 DeviceCapabilities;
    struct _struct_551 FilterResourceRequirements;
    struct _struct_552 ReadWriteConfig;
    struct _struct_553 SetLock;
    struct _struct_554 QueryId;
    struct _struct_555 QueryDeviceText;
    struct _struct_556 UsageNotification;
    struct _struct_557 WaitWake;
    struct _struct_558 PowerSequence;
    struct _struct_559 Power;
    struct _struct_560 StartDevice;
    struct _struct_561 WMI;
    struct _struct_562 Others;
};

union anon__struct_155_bitfield_1 {
    UCHAR CpuThrottled:1; // : bits 0
    UCHAR CycleProfiling:1; // : bits 1
    UCHAR CounterProfiling:1; // : bits 2
    UCHAR Reserved:5; // : bits 3-7
};

struct _struct_155 {
    union anon__struct_155_bitfield_1 field0_0x0;
};

struct _CM_FULL_RESOURCE_DESCRIPTOR {
    INTERFACE_TYPE InterfaceType;
    ULONG BusNumber;
    CM_PARTIAL_RESOURCE_LIST PartialResourceList;
};

struct _CM_RESOURCE_LIST {
    ULONG Count;
    CM_FULL_RESOURCE_DESCRIPTOR List[1];
};

union _union_487 {
    struct _IRP *MasterIrp;
    LONG IrpCount;
    PVOID SystemBuffer;
};

struct _VPB {
    CSHORT Type;
    CSHORT Size;
    USHORT Flags;
    USHORT VolumeLabelLength;
    struct _DEVICE_OBJECT *DeviceObject;
    struct _DEVICE_OBJECT *RealDevice;
    ULONG SerialNumber;
    ULONG ReferenceCount;
    WCHAR VolumeLabel[32];
};

struct _WAIT_CONTEXT_BLOCK {
    KDEVICE_QUEUE_ENTRY WaitQueueEntry;
    PDRIVER_CONTROL DeviceRoutine;
    PVOID DeviceContext;
    ULONG NumberOfMapRegisters;
    PVOID DeviceObject;
    PVOID CurrentIrp;
    PKDPC BufferChainingDpc;
};

union _union_308 {
    LIST_ENTRY ListEntry;
    WAIT_CONTEXT_BLOCK Wcb;
};

union anon__struct_146_bitfield_1 {
    LONG64 Reserved:8; // : bits 0-7
    LONG64 Hint:56; // : bits 8-63
};

struct _struct_146 {
    union anon__struct_146_bitfield_1 field0_0x0;
};

union _union_145 {
    BOOLEAN Busy;
    struct _struct_146 field1;
};

struct _KDEVICE_QUEUE {
    CSHORT Type;
    CSHORT Size;
    LIST_ENTRY DeviceListHead;
    KSPIN_LOCK Lock;
    union _union_145 field4_0x20;
};

union _union_157 {
    BOOLEAN DebugActive;
    struct _struct_158 field1;
};

union _union_156 {
    UCHAR Inserted;
    union _union_157 field1;
    BOOLEAN DpcActive;
};

union _union_154 {
    UCHAR ThreadControlFlags;
    struct _struct_155 field1;
};

union _union_153 {
    union _union_154 field0;
    UCHAR Size;
    UCHAR Hand;
};

union _union_151 {
    UCHAR TimerControlFlags;
    struct _struct_152 field1;
};

union _union_150 {
    union _union_151 field0;
    UCHAR Abandoned;
    UCHAR NpxIrql;
    BOOLEAN Signalling;
};

struct _struct_149 {
    UCHAR Type;
    union _union_150 field1_0x1;
    union _union_153 field2_0x2;
    union _union_156 field3_0x3;
};

union _union_148 {
    struct _struct_149 field0;
    LONG Lock;
};

struct _DISPATCHER_HEADER {
    union _union_148 field0_0x0;
    LONG SignalState;
    LIST_ENTRY WaitListHead;
};

struct _KEVENT {
    DISPATCHER_HEADER Header;
};

struct _KDPC {
    UCHAR Type;
    UCHAR Importance;
    USHORT Number;
    LIST_ENTRY DpcListEntry;
    PKDEFERRED_ROUTINE DeferredRoutine;
    PVOID DeferredContext;
    PVOID SystemArgument1;
    PVOID SystemArgument2;
    PVOID DpcData;
};

struct _DEVICE_OBJECT {
    CSHORT Type;
    USHORT Size;
    LONG ReferenceCount;
    struct _DRIVER_OBJECT *DriverObject;
    struct _DEVICE_OBJECT *NextDevice;
    struct _DEVICE_OBJECT *AttachedDevice;
    struct _IRP *CurrentIrp;
    PIO_TIMER Timer;
    ULONG Flags;
    ULONG Characteristics;
    PVPB Vpb;
    PVOID DeviceExtension;
    ULONG DeviceType;
    CCHAR StackSize;
    union _union_308 Queue;
    ULONG AlignmentRequirement;
    KDEVICE_QUEUE DeviceQueue;
    KDPC Dpc;
    ULONG ActiveThreadCount;
    PSECURITY_DESCRIPTOR SecurityDescriptor;
    KEVENT DeviceLock;
    USHORT SectorSize;
    USHORT Spare1;
    struct _DEVOBJ_EXTENSION *DeviceObjectExtension;
    PVOID Reserved;
};

union anon__struct_208_bitfield_1 {
    ULONG IoPriorityBoosted:1; // : bits 0
    ULONG OwnerReferenced:1; // : bits 1
    ULONG OwnerCount:30; // : bits 2-31
};

struct _struct_208 {
    union anon__struct_208_bitfield_1 field0_0x0;
};

union _union_207 {
    struct _struct_208 field0;
    ULONG TableSize;
};

struct _OWNER_ENTRY {
    ERESOURCE_THREAD OwnerThread;
    union _union_207 field1_0x8;
};

struct _KSEMAPHORE {
    DISPATCHER_HEADER Header;
    LONG Limit;
};

struct _FAST_IO_DISPATCH {
    ULONG SizeOfFastIoDispatch;
    PFAST_IO_CHECK_IF_POSSIBLE FastIoCheckIfPossible;
    PFAST_IO_READ FastIoRead;
    PFAST_IO_WRITE FastIoWrite;
    PFAST_IO_QUERY_BASIC_INFO FastIoQueryBasicInfo;
    PFAST_IO_QUERY_STANDARD_INFO FastIoQueryStandardInfo;
    PFAST_IO_LOCK FastIoLock;
    PFAST_IO_UNLOCK_SINGLE FastIoUnlockSingle;
    PFAST_IO_UNLOCK_ALL FastIoUnlockAll;
    PFAST_IO_UNLOCK_ALL_BY_KEY FastIoUnlockAllByKey;
    PFAST_IO_DEVICE_CONTROL FastIoDeviceControl;
    PFAST_IO_ACQUIRE_FILE AcquireFileForNtCreateSection;
    PFAST_IO_RELEASE_FILE ReleaseFileForNtCreateSection;
    PFAST_IO_DETACH_DEVICE FastIoDetachDevice;
    PFAST_IO_QUERY_NETWORK_OPEN_INFO FastIoQueryNetworkOpenInfo;
    PFAST_IO_ACQUIRE_FOR_MOD_WRITE AcquireForModWrite;
    PFAST_IO_MDL_READ MdlRead;
    PFAST_IO_MDL_READ_COMPLETE MdlReadComplete;
    PFAST_IO_PREPARE_MDL_WRITE PrepareMdlWrite;
    PFAST_IO_MDL_WRITE_COMPLETE MdlWriteComplete;
    PFAST_IO_READ_COMPRESSED FastIoReadCompressed;
    PFAST_IO_WRITE_COMPRESSED FastIoWriteCompressed;
    PFAST_IO_MDL_READ_COMPLETE_COMPRESSED MdlReadCompleteCompressed;
    PFAST_IO_MDL_WRITE_COMPLETE_COMPRESSED MdlWriteCompleteCompressed;
    PFAST_IO_QUERY_OPEN FastIoQueryOpen;
    PFAST_IO_RELEASE_FOR_MOD_WRITE ReleaseForModWrite;
    PFAST_IO_ACQUIRE_FOR_CCFLUSH AcquireForCcFlush;
    PFAST_IO_RELEASE_FOR_CCFLUSH ReleaseForCcFlush;
};

struct _COMPRESSED_DATA_INFO {
};

struct _ETHREAD {
};

struct _DRIVER_OBJECT {
    CSHORT Type;
    CSHORT Size;
    PDEVICE_OBJECT DeviceObject;
    ULONG Flags;
    PVOID DriverStart;
    ULONG DriverSize;
    PVOID DriverSection;
    PDRIVER_EXTENSION DriverExtension;
    UNICODE_STRING DriverName;
    PUNICODE_STRING HardwareDatabase;
    struct _FAST_IO_DISPATCH *FastIoDispatch;
    PDRIVER_INITIALIZE DriverInit;
    PDRIVER_STARTIO DriverStartIo;
    PDRIVER_UNLOAD DriverUnload;
    PDRIVER_DISPATCH MajorFunction[28];
};

struct _IO_COMPLETION_CONTEXT {
    PVOID Port;
    PVOID Key;
};

struct _DRIVER_EXTENSION {
    struct _DRIVER_OBJECT *DriverObject;
    PDRIVER_ADD_DEVICE AddDevice;
    ULONG Count;
    UNICODE_STRING ServiceKeyName;
};

struct _struct_480 {
    ULONG Priority;
    ULONG Reserved1;
    ULONG Reserved2;
};

struct _struct_473 {
    ULONG Length;
    ULONG Alignment;
    PHYSICAL_ADDRESS MinimumAddress;
    PHYSICAL_ADDRESS MaximumAddress;
};

struct _struct_477 {
    ULONG Length;
    ULONG Alignment;
    PHYSICAL_ADDRESS MinimumAddress;
    PHYSICAL_ADDRESS MaximumAddress;
};

struct _struct_474 {
    ULONG Length;
    ULONG Alignment;
    PHYSICAL_ADDRESS MinimumAddress;
    PHYSICAL_ADDRESS MaximumAddress;
};

struct _struct_476 {
    ULONG MinimumChannel;
    ULONG MaximumChannel;
};

struct _struct_479 {
    ULONG Length;
    ULONG MinBusNumber;
    ULONG MaxBusNumber;
    ULONG Reserved;
};

struct _struct_475 {
    ULONG MinimumVector;
    ULONG MaximumVector;
};

struct _struct_478 {
    ULONG Data[3];
};

union _union_472 {
    struct _struct_473 Port;
    struct _struct_474 Memory;
    struct _struct_475 Interrupt;
    struct _struct_476 Dma;
    struct _struct_477 Generic;
    struct _struct_478 DevicePrivate;
    struct _struct_479 BusNumber;
    struct _struct_480 ConfigData;
};

union _union_329 {
    NTSTATUS Status;
    PVOID Pointer;
};

struct _IO_RESOURCE_DESCRIPTOR {
    UCHAR Option;
    UCHAR Type;
    UCHAR ShareDisposition;
    UCHAR Spare1;
    USHORT Flags;
    USHORT Spare2;
    union _union_472 u;
};

struct _IO_RESOURCE_LIST {
    USHORT Version;
    USHORT Revision;
    ULONG Count;
    IO_RESOURCE_DESCRIPTOR Descriptors[1];
};

struct _IO_RESOURCE_REQUIREMENTS_LIST {
    ULONG ListSize;
    INTERFACE_TYPE InterfaceType;
    ULONG BusNumber;
    ULONG SlotNumber;
    ULONG Reserved[3];
    ULONG AlternativeLists;
    IO_RESOURCE_LIST List[1];
};

struct _KTHREAD {
};

struct _IO_STATUS_BLOCK {
    union _union_329 field0_0x0;
    ULONG_PTR Information;
};

struct _IRP {
    CSHORT Type;
    USHORT Size;
    struct _MDL *MdlAddress;
    ULONG Flags;
    union _union_487 AssociatedIrp;
    LIST_ENTRY ThreadListEntry;
    IO_STATUS_BLOCK IoStatus;
    KPROCESSOR_MODE RequestorMode;
    BOOLEAN PendingReturned;
    CHAR StackCount;
    CHAR CurrentLocation;
    BOOLEAN Cancel;
    KIRQL CancelIrql;
    CCHAR ApcEnvironment;
    UCHAR AllocationFlags;
    PIO_STATUS_BLOCK UserIosb;
    PKEVENT UserEvent;
    union _union_489 Overlay;
    PDRIVER_CANCEL CancelRoutine;
    PVOID UserBuffer;
    union _union_492 Tail;
};

struct _EPROCESS {
};

struct _IO_TIMER {
};

struct _FILE_GET_QUOTA_INFORMATION {
};

union _union_210 {
    PVOID Address;
    ULONG_PTR CreatorBackTraceIndex;
};

struct _FILE_BASIC_INFORMATION {
    LARGE_INTEGER CreationTime;
    LARGE_INTEGER LastAccessTime;
    LARGE_INTEGER LastWriteTime;
    LARGE_INTEGER ChangeTime;
    ULONG FileAttributes;
};

union anon__struct_352_bitfield_1 {
    ULONG DeviceD1:1; // : bits 0
    ULONG DeviceD2:1; // : bits 1
    ULONG LockSupported:1; // : bits 2
    ULONG EjectSupported:1; // : bits 3
    ULONG Removable:1; // : bits 4
    ULONG DockDevice:1; // : bits 5
    ULONG UniqueID:1; // : bits 6
    ULONG SilentInstall:1; // : bits 7
    ULONG RawDeviceOK:1; // : bits 8
    ULONG SurpriseRemovalOK:1; // : bits 9
    ULONG WakeFromD0:1; // : bits 10
    ULONG WakeFromD1:1; // : bits 11
    ULONG WakeFromD2:1; // : bits 12
    ULONG WakeFromD3:1; // : bits 13
    ULONG HardwareDisabled:1; // : bits 14
    ULONG NonDynamic:1; // : bits 15
    ULONG WarmEjectSupported:1; // : bits 16
    ULONG NoDisplayInUI:1; // : bits 17
    ULONG Reserved:14; // : bits 18-31
};

struct _FILE_OBJECT {
    CSHORT Type;
    CSHORT Size;
    PDEVICE_OBJECT DeviceObject;
    PVPB Vpb;
    PVOID FsContext;
    PVOID FsContext2;
    PSECTION_OBJECT_POINTERS SectionObjectPointer;
    PVOID PrivateCacheMap;
    NTSTATUS FinalStatus;
    struct _FILE_OBJECT *RelatedFileObject;
    BOOLEAN LockOperation;
    BOOLEAN DeletePending;
    BOOLEAN ReadAccess;
    BOOLEAN WriteAccess;
    BOOLEAN DeleteAccess;
    BOOLEAN SharedRead;
    BOOLEAN SharedWrite;
    BOOLEAN SharedDelete;
    ULONG Flags;
    UNICODE_STRING FileName;
    LARGE_INTEGER CurrentByteOffset;
    ULONG Waiters;
    ULONG Busy;
    PVOID LastLock;
    KEVENT Lock;
    KEVENT Event;
    PIO_COMPLETION_CONTEXT CompletionContext;
    KSPIN_LOCK IrpListLock;
    LIST_ENTRY IrpList;
    PVOID FileObjectExtension;
};

struct _SECURITY_QUALITY_OF_SERVICE {
    ULONG Length;
    SECURITY_IMPERSONATION_LEVEL ImpersonationLevel;
    SECURITY_CONTEXT_TRACKING_MODE ContextTrackingMode;
    BOOLEAN EffectiveOnly;
};

struct _ERESOURCE {
    LIST_ENTRY SystemResourcesList;
    POWNER_ENTRY OwnerTable;
    SHORT ActiveCount;
    USHORT Flag;
    PKSEMAPHORE SharedWaiters;
    PKEVENT ExclusiveWaiters;
    OWNER_ENTRY OwnerEntry;
    ULONG ActiveEntries;
    ULONG ContentionCount;
    ULONG NumberOfSharedWaiters;
    ULONG NumberOfExclusiveWaiters;
    PVOID Reserved2;
    union _union_210 field12_0x58;
    KSPIN_LOCK SpinLock;
};

struct _DEVICE_CAPABILITIES {
    USHORT Size;
    USHORT Version;
    union anon__struct_352_bitfield_1 field2_0x4;
    ULONG Address;
    ULONG UINumber;
    SYSTEM_POWER_STATE SystemWake;
    DEVICE_POWER_STATE DeviceWake;
    ULONG D1Latency;
    ULONG D2Latency;
    ULONG D3Latency;
};

struct _INTERFACE {
    USHORT Size;
    USHORT Version;
    PVOID Context;
    PINTERFACE_REFERENCE InterfaceReference;
    PINTERFACE_DEREFERENCE InterfaceDereference;
};

struct _POWER_SEQUENCE {
    ULONG SequenceD1;
    ULONG SequenceD2;
    ULONG SequenceD3;
};

struct _IO_STACK_LOCATION {
    UCHAR MajorFunction;
    UCHAR MinorFunction;
    UCHAR Flags;
    UCHAR Control;
    union _union_522 Parameters;
    PDEVICE_OBJECT DeviceObject;
    PFILE_OBJECT FileObject;
    PIO_COMPLETION_ROUTINE CompletionRoutine;
    PVOID Context;
};

struct _DEVOBJ_EXTENSION {
    CSHORT Type;
    USHORT Size;
    PDEVICE_OBJECT DeviceObject;
};

struct _SECTION_OBJECT_POINTERS {
    PVOID DataSectionObject;
    PVOID SharedCacheMap;
    PVOID ImageSectionObject;
};

struct _MDL {
    struct _MDL *Next;
    CSHORT Size;
    CSHORT MdlFlags;
    struct _EPROCESS *Process;
    PVOID MappedSystemVa;
    PVOID StartVa;
    ULONG ByteCount;
    ULONG ByteOffset;
};

struct _FILE_NETWORK_OPEN_INFORMATION {
    LARGE_INTEGER CreationTime;
    LARGE_INTEGER LastAccessTime;
    LARGE_INTEGER LastWriteTime;
    LARGE_INTEGER ChangeTime;
    LARGE_INTEGER AllocationSize;
    LARGE_INTEGER EndOfFile;
    ULONG FileAttributes;
};

struct _SCSI_REQUEST_BLOCK {
};

typedef struct _IO_REMOVE_LOCK _IO_REMOVE_LOCK, *P_IO_REMOVE_LOCK;

typedef struct _IO_REMOVE_LOCK *PIO_REMOVE_LOCK;

typedef struct _IO_REMOVE_LOCK_COMMON_BLOCK _IO_REMOVE_LOCK_COMMON_BLOCK, *P_IO_REMOVE_LOCK_COMMON_BLOCK;

typedef struct _IO_REMOVE_LOCK_COMMON_BLOCK IO_REMOVE_LOCK_COMMON_BLOCK;

struct _IO_REMOVE_LOCK_COMMON_BLOCK {
    BOOLEAN Removed;
    BOOLEAN Reserved[3];
    LONG IoCount;
    KEVENT RemoveEvent;
};

struct _IO_REMOVE_LOCK {
    IO_REMOVE_LOCK_COMMON_BLOCK Common;
};

typedef enum _LOCK_OPERATION {
    IoReadAccess=0,
    IoWriteAccess=1,
    IoModifyAccess=2
} _LOCK_OPERATION;

typedef enum _LOCK_OPERATION LOCK_OPERATION;

typedef enum enum_368 {
    DevicePropertyDeviceDescription=0,
    DevicePropertyHardwareID=1,
    DevicePropertyCompatibleIDs=2,
    DevicePropertyBootConfiguration=3,
    DevicePropertyBootConfigurationTranslated=4,
    DevicePropertyClassName=5,
    DevicePropertyClassGuid=6,
    DevicePropertyDriverKeyName=7,
    DevicePropertyManufacturer=8,
    DevicePropertyFriendlyName=9,
    DevicePropertyLocationInformation=10,
    DevicePropertyPhysicalDeviceObjectName=11,
    DevicePropertyBusTypeGuid=12,
    DevicePropertyLegacyBusType=13,
    DevicePropertyBusNumber=14,
    DevicePropertyEnumeratorName=15,
    DevicePropertyAddress=16,
    DevicePropertyUINumber=17,
    DevicePropertyInstallState=18,
    DevicePropertyRemovalPolicy=19,
    DevicePropertyResourceRequirements=20,
    DevicePropertyAllocatedResources=21,
    DevicePropertyContainerID=22
} enum_368;

typedef enum enum_368 DEVICE_REGISTRY_PROPERTY;

typedef struct _CLIENT_ID _CLIENT_ID, *P_CLIENT_ID;

typedef struct _CLIENT_ID *PCLIENT_ID;

struct _CLIENT_ID {
    HANDLE UniqueProcess;
    HANDLE UniqueThread;
};

typedef struct _OBJECT_ATTRIBUTES _OBJECT_ATTRIBUTES, *P_OBJECT_ATTRIBUTES;

typedef struct _OBJECT_ATTRIBUTES *POBJECT_ATTRIBUTES;

struct _OBJECT_ATTRIBUTES {
    ULONG Length;
    HANDLE RootDirectory;
    PUNICODE_STRING ObjectName;
    ULONG Attributes;
    PVOID SecurityDescriptor;
    PVOID SecurityQualityOfService;
};

typedef struct _OBJECT_HANDLE_INFORMATION _OBJECT_HANDLE_INFORMATION, *P_OBJECT_HANDLE_INFORMATION;

struct _OBJECT_HANDLE_INFORMATION {
    ULONG HandleAttributes;
    ACCESS_MASK GrantedAccess;
};

typedef enum _POOL_TYPE {
    NonPagedPool=0,
    PagedPool=1,
    NonPagedPoolMustSucceed=2,
    DontUseThisType=3,
    NonPagedPoolCacheAligned=4,
    PagedPoolCacheAligned=5,
    NonPagedPoolCacheAlignedMustS=6,
    MaxPoolType=7,
    NonPagedPoolSession=32,
    PagedPoolSession=33,
    NonPagedPoolMustSucceedSession=34,
    DontUseThisTypeSession=35,
    NonPagedPoolCacheAlignedSession=36,
    PagedPoolCacheAlignedSession=37,
    NonPagedPoolCacheAlignedMustSSession=38
} _POOL_TYPE;

typedef enum _POOL_TYPE POOL_TYPE;

typedef enum _EVENT_TYPE {
    NotificationEvent=0,
    SynchronizationEvent=1
} _EVENT_TYPE;

typedef enum _EVENT_TYPE EVENT_TYPE;

typedef struct _OBJECT_TYPE _OBJECT_TYPE, *P_OBJECT_TYPE;

typedef struct _OBJECT_TYPE *POBJECT_TYPE;

struct _OBJECT_TYPE {
};

typedef HANDLE *PHANDLE;

typedef void (KSTART_ROUTINE)(PVOID);

typedef ulonglong size_t;

typedef struct _DRIVER_OBJECT *PDRIVER_OBJECT;

typedef struct _KEVENT *PRKEVENT;

typedef longlong LONG_PTR;

typedef struct _IRP *PIRP;

typedef struct _GUID _GUID, *P_GUID;

struct _GUID {
    ulong Data1;
    ushort Data2;
    ushort Data3;
    uchar Data4[8];
};

typedef ULONG_PTR SIZE_T;

typedef KSTART_ROUTINE *PKSTART_ROUTINE;

typedef UNICODE_STRING *PCUNICODE_STRING;

typedef enum _KWAIT_REASON {
    Executive=0,
    FreePage=1,
    PageIn=2,
    PoolAllocation=3,
    DelayExecution=4,
    Suspended=5,
    UserRequest=6,
    WrExecutive=7,
    WrFreePage=8,
    WrPageIn=9,
    WrPoolAllocation=10,
    WrDelayExecution=11,
    WrSuspended=12,
    WrUserRequest=13,
    WrEventPair=14,
    WrQueue=15,
    WrLpcReceive=16,
    WrLpcReply=17,
    WrVirtualMemory=18,
    WrPageOut=19,
    WrRendezvous=20,
    WrKeyedEvent=21,
    WrTerminated=22,
    WrProcessInSwap=23,
    WrCpuRateControl=24,
    WrCalloutStack=25,
    WrKernel=26,
    WrResource=27,
    WrPushLock=28,
    WrMutex=29,
    WrQuantumEnd=30,
    WrDispatchInt=31,
    WrPreempted=32,
    WrYieldExecution=33,
    WrFastMutex=34,
    WrGuardedMutex=35,
    WrRundown=36,
    MaximumWaitReason=37
} _KWAIT_REASON;

typedef enum _KWAIT_REASON KWAIT_REASON;

typedef ulong *PULONG;

typedef CHAR *PCSTR;

typedef struct _OBJECT_HANDLE_INFORMATION *POBJECT_HANDLE_INFORMATION;

typedef LONG KPRIORITY;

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

typedef struct IMAGE_FILE_HEADER IMAGE_FILE_HEADER, *PIMAGE_FILE_HEADER;

typedef struct IMAGE_OPTIONAL_HEADER64 IMAGE_OPTIONAL_HEADER64, *PIMAGE_OPTIONAL_HEADER64;

typedef struct IMAGE_DATA_DIRECTORY IMAGE_DATA_DIRECTORY, *PIMAGE_DATA_DIRECTORY;

struct IMAGE_FILE_HEADER {
    word Machine; // 34404
    word NumberOfSections;
    dword TimeDateStamp;
    dword PointerToSymbolTable;
    dword NumberOfSymbols;
    word SizeOfOptionalHeader;
    word Characteristics;
};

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

struct IMAGE_NT_HEADERS64 {
    char Signature[4];
    struct IMAGE_FILE_HEADER FileHeader;
    struct IMAGE_OPTIONAL_HEADER64 OptionalHeader;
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

typedef struct IMAGE_RESOURCE_DIRECTORY IMAGE_RESOURCE_DIRECTORY, *PIMAGE_RESOURCE_DIRECTORY;

struct IMAGE_RESOURCE_DIRECTORY {
    dword Characteristics;
    dword TimeDateStamp;
    word MajorVersion;
    word MinorVersion;
    word NumberOfNamedEntries;
    word NumberOfIdEntries;
};

typedef union IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion, *PIMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion;

union IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion {
    struct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct IMAGE_RESOURCE_DIRECTORY_ENTRY_NameStruct;
    dword Name;
    word Id;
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

union IMAGE_RESOURCE_DIRECTORY_ENTRY {
    union IMAGE_RESOURCE_DIRECTORY_ENTRY_NameUnion NameUnion;
    union IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion DirectoryUnion;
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

typedef struct VarFileInfo VarFileInfo, *PVarFileInfo;

struct VarFileInfo {
    word wLength;
    word wValueLength;
    word wType;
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
      KeSetEvent((PRKEVENT)(param_1 + 0x160),0,'\0');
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
    KeSetEvent((PRKEVENT)(param_1 + 0x160),0,'\0');
  }
  return;
}



undefined8 FUN_1c00010a0(PDRIVER_OBJECT param_1,PDEVICE_OBJECT param_2)

{
  undefined4 *puVar1;
  NTSTATUS NVar2;
  undefined4 extraout_var;
  PDEVICE_OBJECT p_Var3;
  undefined8 uVar4;
  PDEVICE_OBJECT local_res18 [2];
  
  local_res18[0] = (PDEVICE_OBJECT)0x0;
  NVar2 = IoCreateDevice(param_1,0x1a0,(PUNICODE_STRING)0x0,0x29,0x100,'\0',local_res18);
  uVar4 = CONCAT44(extraout_var,NVar2);
  if (NVar2 == 0) {
    p_Var3 = IoAttachDeviceToDeviceStack(local_res18[0],param_2);
    if (p_Var3 == (PDEVICE_OBJECT)0x0) {
      IoDeleteDevice(local_res18[0]);
      uVar4 = 0xc0000001;
    }
    else {
      puVar1 = (undefined4 *)local_res18[0]->DeviceExtension;
      *puVar1 = 0xc80000;
      memset(puVar1 + 4,0,200);
      *(undefined4 **)(puVar1 + 2) = puVar1 + 4;
      *(undefined8 *)(puVar1 + 0x3e) = 0;
      local_res18[0]->Flags = local_res18[0]->Flags | 0x2004;
      local_res18[0]->Flags = local_res18[0]->Flags & 0xffffff7f;
      *(PDEVICE_OBJECT *)(puVar1 + 0x36) = param_2;
      puVar1[0x42] = 0xffffffff;
      *(PDEVICE_OBJECT *)(puVar1 + 0x38) = local_res18[0];
      *(PDEVICE_OBJECT *)(puVar1 + 0x3a) = p_Var3;
      puVar1[0x46] = 2;
      *(undefined2 *)((longlong)puVar1 + 0x105) = 1;
      *(undefined *)((longlong)puVar1 + 0x107) = 0;
      IoInitializeRemoveLockEx((PIO_REMOVE_LOCK)(puVar1 + 0x4c),0x48746142,10,0x14,0x20);
      puVar1[0x66] = 0;
      KeInitializeEvent((PRKEVENT)(puVar1 + 0x60),NotificationEvent,'\0');
      puVar1[0x56] = 1;
      *(undefined *)(puVar1 + 0x5e) = 0;
      KeInitializeEvent((PRKEVENT)(puVar1 + 0x58),SynchronizationEvent,'\0');
      uVar4 = 0;
    }
  }
  return uVar4;
}



NTSTATUS FUN_1c0001240(longlong param_1,longlong param_2)

{
  PIO_REMOVE_LOCK RemoveLock;
  longlong lVar1;
  NTSTATUS NVar2;
  
  lVar1 = *(longlong *)(param_1 + 0x40);
  RemoveLock = (PIO_REMOVE_LOCK)(lVar1 + 0x130);
  NVar2 = IoAcquireRemoveLockEx(RemoveLock,(PVOID)0x48746142,"",1,0x20);
  if (NVar2 < 0) {
    NVar2 = -0x3ffffff2;
    *(undefined4 *)(param_2 + 0x30) = 0xc000000e;
    IofCompleteRequest((PIRP)param_2,'\0');
  }
  else {
    *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
    *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
    NVar2 = IofCallDriver(*(PDEVICE_OBJECT *)(lVar1 + 0xe8),(PIRP)param_2);
    IoReleaseRemoveLockEx(RemoveLock,(PVOID)0x48746142,0x20);
  }
  return NVar2;
}



void FUN_1c0001300(longlong param_1,longlong param_2)

{
  longlong lVar1;
  
  lVar1 = *(longlong *)(param_1 + 0x40);
  *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
  *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
  IofCallDriver(*(PDEVICE_OBJECT *)(lVar1 + 0xe8),(PIRP)param_2);
  return;
}



void _guard_check_icall(void)

{
  return;
}



ulonglong FUN_1c0001350(longlong param_1,ulonglong param_2)

{
  ULONG_PTR *pUVar1;
  uint *puVar2;
  PIO_REMOVE_LOCK RemoveLock;
  _union_497 *p_Var3;
  byte bVar4;
  longlong lVar5;
  longlong lVar6;
  undefined8 *puVar7;
  bool bVar8;
  int iVar9;
  int extraout_EAX;
  int extraout_EAX_00;
  undefined8 uVar10;
  ulonglong uVar11;
  ulonglong unaff_RBX;
  uint uVar12;
  undefined4 uVar13;
  _KEVENT local_38;
  
  lVar5 = *(longlong *)(param_1 + 0x40);
  lVar6 = *(longlong *)(param_2 + 0xb8);
  uVar11 = 0x48746142;
  RemoveLock = (PIO_REMOVE_LOCK)(lVar5 + 0x130);
  bVar8 = false;
  iVar9 = -0x3fffff45;
  IoAcquireRemoveLockEx(RemoveLock,(PVOID)0x48746142,"",1,0x20);
  bVar4 = *(byte *)(lVar6 + 1);
  uVar13 = (undefined4)(param_2 >> 0x20);
  if (bVar4 < 6) {
    if (bVar4 == 5) {
LAB_1c0001433:
      iVar9 = 0;
LAB_1c00015cd:
      (((PIRP)param_2)->IoStatus).field0_0x0.Status = iVar9;
LAB_1c00015d0:
      if (-1 < iVar9) goto LAB_1c00015ef;
    }
    else {
      if (bVar4 == 0) {
        if (*(char *)(lVar5 + 0x105) == '\0') {
LAB_1c000144e:
          KeInitializeEvent(&local_38,SynchronizationEvent,'\0');
          puVar7 = *(undefined8 **)(param_2 + 0xb8);
          puVar7[-9] = *puVar7;
          puVar7[-8] = puVar7[1];
          puVar7[-7] = puVar7[2];
          puVar7[-6] = puVar7[3];
          *(undefined4 *)(puVar7 + -5) = *(undefined4 *)(puVar7 + 4);
          *(undefined4 *)((longlong)puVar7 + -0x24) = *(undefined4 *)((longlong)puVar7 + 0x24);
          *(undefined4 *)(puVar7 + -4) = *(undefined4 *)(puVar7 + 5);
          *(undefined4 *)((longlong)puVar7 + -0x1c) = *(undefined4 *)((longlong)puVar7 + 0x2c);
          puVar7[-3] = puVar7[6];
          *(undefined *)((longlong)puVar7 + -0x45) = 0;
          lVar6 = *(longlong *)(param_2 + 0xb8);
          *(code **)(lVar6 + -0x10) = FUN_1c0002320;
          *(_KEVENT **)(lVar6 + -8) = &local_38;
          *(undefined *)(lVar6 + -0x45) = 0xe0;
          *(undefined4 *)(param_2 + 0x30) = 0;
          uVar11 = param_2;
          iVar9 = IofCallDriver(*(PDEVICE_OBJECT *)(lVar5 + 0xe8),(PIRP)param_2);
          if (iVar9 == 0x103) {
            uVar11 = 0;
            KeWaitForSingleObject(&local_38,Executive,'\0','\0',(PLARGE_INTEGER)0x0);
            iVar9 = *(int *)(param_2 + 0x30);
          }
          if (-1 < iVar9) {
            uVar12 = FUN_1c00045b0(param_1,uVar11);
            param_2 = CONCAT44(uVar13,uVar12);
            if (-1 < extraout_EAX) goto LAB_1c000151e;
          }
          *(undefined *)(lVar5 + 0x107) = 1;
          IoInvalidateDeviceState(*(PDEVICE_OBJECT *)(lVar5 + 0xd8));
LAB_1c000151e:
          (((PIRP)param_2)->IoStatus).field0_0x0.Status = 0;
          IofCompleteRequest((PIRP)param_2,'\0');
          IoReleaseRemoveLockEx(RemoveLock,(PVOID)0x48746142,0x20);
          return unaff_RBX;
        }
        *(undefined2 *)(lVar5 + 0x105) = 0x100;
        goto LAB_1c0001433;
      }
      if (bVar4 == 1) {
LAB_1c000156c:
        FUN_1c0004bc4(param_1);
        goto LAB_1c0001433;
      }
      if (bVar4 == 2) {
        IoReleaseRemoveLockAndWaitEx(RemoveLock,(PVOID)0x48746142,0x20);
        bVar8 = true;
        IoDetachDevice(*(PDEVICE_OBJECT *)(lVar5 + 0xe8));
        IoDeleteDevice((PDEVICE_OBJECT)param_1);
        goto LAB_1c0001433;
      }
      if (bVar4 == 3) goto LAB_1c000144e;
      if (bVar4 == 4) {
        uVar10 = FUN_1c0004bc4(param_1);
        iVar9 = (int)uVar10;
        goto LAB_1c00015c5;
      }
    }
    if (iVar9 != -0x3fffff45) {
      IofCompleteRequest((PIRP)param_2,'\0');
      goto LAB_1c0001612;
    }
  }
  else {
    if (bVar4 == 6) {
      iVar9 = 0;
LAB_1c00015c5:
      if (iVar9 != -0x3fffff45) goto LAB_1c00015cd;
      goto LAB_1c00015d0;
    }
    if (bVar4 == 9) {
      puVar2 = (uint *)(*(longlong *)(lVar6 + 8) + 4);
      *puVar2 = *puVar2 | 0x210;
      goto LAB_1c0001433;
    }
    if (bVar4 == 0x14) {
      if (*(char *)(lVar5 + 0x106) == '\x01') {
        *(undefined *)(lVar5 + 0x106) = 0;
        uVar12 = FUN_1c00045b0(param_1,uVar11);
        param_2 = CONCAT44(uVar13,uVar12);
        if (extraout_EAX_00 < 0) {
          *(undefined *)(lVar5 + 0x107) = 1;
        }
      }
      if (*(char *)(lVar5 + 0x107) != '\0') {
        pUVar1 = &(((PIRP)param_2)->IoStatus).Information;
        *pUVar1 = *pUVar1 | 4;
      }
      goto LAB_1c0001433;
    }
    if (bVar4 == 0x17) goto LAB_1c000156c;
  }
LAB_1c00015ef:
  ((PIRP)param_2)->CurrentLocation = ((PIRP)param_2)->CurrentLocation + '\x01';
  p_Var3 = &(((PIRP)param_2)->Tail).Overlay.field3_0x30.field1_0x10;
  p_Var3->CurrentStackLocation = p_Var3->CurrentStackLocation + 1;
  IofCallDriver(*(PDEVICE_OBJECT *)(lVar5 + 0xe8),(PIRP)param_2);
LAB_1c0001612:
  if (!bVar8) {
    IoReleaseRemoveLockEx(RemoveLock,(PVOID)0x48746142,0x20);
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
  PoStartNextPowerIrp((_IRP *)param_2);
  *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
  *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
  PoCallDriver(*(_DEVICE_OBJECT **)(lVar2 + 0xe8),(_IRP *)param_2);
  return;
}



undefined8 FUN_1c0001710(void)

{
  return 0xc0000001;
}



void FUN_1c0001720(SIZE_T param_1)

{
  ExAllocatePoolWithTag(0x200,param_1,0x48746142);
  return;
}



ushort * FUN_1c000174c(ushort *param_1,undefined8 *param_2)

{
  ushort uVar1;
  longlong lVar2;
  PVOID _Dst;
  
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
  _Dst = ExAllocatePoolWithTag(PagedPool,(ulonglong)uVar1,0x48746142);
  *(PVOID *)(param_1 + 4) = _Dst;
  if (_Dst == (PVOID)0x0) {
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
  NTSTATUS NVar1;
  ushort uVar2;
  _UNICODE_STRING local_18;
  
  uVar2 = *param_2 + *param_1 + 2;
  local_18.Buffer = (PWSTR)0x0;
  local_18._0_8_ = (ulonglong)uVar2 << 0x10;
  local_18.Buffer = (PWSTR)ExAllocatePoolWithTag(PagedPool,(ulonglong)uVar2,0x48746142);
  if (local_18.Buffer == (PWSTR)0x0) {
    NVar1 = -0x3fffff66;
  }
  else {
    memset(local_18.Buffer,0,(ulonglong)local_18._0_8_ >> 0x10 & 0xffff);
    RtlCopyUnicodeString(&local_18,(PCUNICODE_STRING)param_1);
    NVar1 = RtlAppendUnicodeStringToString(&local_18,(PCUNICODE_STRING)param_2);
    if ((*(char *)(param_1 + 10) == '\x01') && (*(PVOID *)(param_1 + 4) != (PVOID)0x0)) {
      ExFreePoolWithTag(*(PVOID *)(param_1 + 4),0);
    }
    *param_1 = local_18.Length;
    *(PWSTR *)(param_1 + 4) = local_18.Buffer;
    param_1[1] = local_18.MaximumLength;
    *(undefined *)(param_1 + 10) = 1;
  }
  *(NTSTATUS *)(param_1 + 8) = NVar1;
  return;
}



undefined8 FUN_1c00018e0(ushort *param_1,undefined8 *param_2)

{
  char *pcVar1;
  undefined8 uVar2;
  char *pcVar3;
  
  pcVar1 = (char *)ExAllocatePoolWithTag(PagedPool,(ulonglong)((*param_1 >> 1) + 1),0x48746142);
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
  NTSTATUS NVar6;
  bool bVar7;
  _LARGE_INTEGER local_res8;
  
  lVar2 = *(longlong *)(param_1 + 0x40);
  NVar6 = -0x3fffff45;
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
    local_res8.QuadPart = -10000000;
    KeWaitForSingleObject((PVOID)(lVar2 + 0x180),Executive,'\0','\0',&local_res8);
  }
  cVar4 = FUN_1c0001008(lVar2);
  if (cVar4 == '\0') {
    NVar6 = -0x3ffffd4a;
    *(undefined4 *)(param_2 + 0x30) = 0xc00002b6;
    IofCompleteRequest((PIRP)param_2,'\0');
  }
  else {
    if ((*(longlong **)(lVar2 + 0xf8) != (longlong *)0x0) &&
       (lVar3 = **(longlong **)(lVar2 + 0xf8), lVar3 != 0)) {
      NVar6 = BatteryClassIoctl(lVar3,param_2);
    }
    FUN_1c0001060(lVar2);
  }
  if (NVar6 == -0x3fffff45) {
    *(char *)(param_2 + 0x43) = *(char *)(param_2 + 0x43) + '\x01';
    *(longlong *)(param_2 + 0xb8) = *(longlong *)(param_2 + 0xb8) + 0x48;
    NVar6 = IofCallDriver(*(PDEVICE_OBJECT *)(lVar2 + 0xe8),(PIRP)param_2);
  }
  return NVar6;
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
  uint *P;
  longlong *plVar6;
  ulonglong uVar7;
  short sVar8;
  int iVar9;
  int iVar10;
  short sVar11;
  uint uVar12;
  uint local_res8 [2];
  uint local_58;
  uint local_54;
  uint local_50;
  uint local_4c;
  uint local_48 [2];
  uint *local_40;
  undefined4 local_38;
  char local_34;
  
  P = (uint *)0x0;
  uVar12 = 0;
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
  iVar10 = 0;
  iVar9 = 0;
  local_38 = 0;
  if (param_3 == 0) {
    P = (uint *)(lVar1 + 0x30);
    uVar12 = 0x24;
    iVar10 = iVar9;
    goto LAB_1c0002295;
  }
  sVar11 = 0;
  if (param_3 == 1) {
    cVar3 = FUN_1c0005734(lVar1,0x18,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar6 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x18);
      sVar8 = sVar11;
      if (plVar6 != (longlong *)0x0) {
        sVar8 = *(short *)(*plVar6 + 4);
      }
      uVar7 = FUN_1c0004068(local_res8[0],sVar8,-2);
      local_res8[0] =
           (uint)((int)((uVar7 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    local_58 = -(uint)(cVar3 != '\0') & local_res8[0];
    cVar3 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0x19,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar6 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x19);
      sVar8 = sVar11;
      if (plVar6 != (longlong *)0x0) {
        sVar8 = *(short *)(*plVar6 + 4);
      }
      uVar7 = FUN_1c0004068(local_res8[0],sVar8,-2);
      local_res8[0] =
           (uint)((int)((uVar7 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    local_50 = -(uint)(cVar3 != '\0') & local_res8[0];
    cVar3 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0x17,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar6 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x17);
      sVar8 = sVar11;
      if (plVar6 != (longlong *)0x0) {
        sVar8 = *(short *)(*plVar6 + 4);
      }
      uVar7 = FUN_1c0004068(local_res8[0],sVar8,-2);
      local_res8[0] =
           (uint)((int)((uVar7 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    local_54 = -(uint)(cVar3 != '\0') & local_res8[0];
    cVar3 = FUN_1c0005734(*(longlong *)(param_1 + 0xf8),0x14,local_res8,'\0');
    if ((cVar3 != '\0') && (*(char *)(*(longlong *)(param_1 + 0xf8) + 0x11) == '\0')) {
      plVar6 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x14);
      if (plVar6 != (longlong *)0x0) {
        sVar11 = *(short *)(*plVar6 + 4);
      }
      uVar7 = FUN_1c0004068(local_res8[0],sVar11,-2);
      local_res8[0] =
           (uint)((int)((uVar7 & 0xffffffff) / 100) * *(int *)(*(longlong *)(param_1 + 0xf8) + 0x28)
                 ) / 0xe10;
    }
    P = &local_58;
    uVar12 = 0x10;
    local_4c = -(uint)(cVar3 != '\0') & local_res8[0];
    iVar10 = iVar9;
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
            P = (uint *)(lVar1 + 0x88);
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
              puVar4 = P;
              if (puVar5 != (ushort *)0x0) {
                puVar4 = (uint *)FUN_1c000174c(puVar5,(undefined8 *)L"1000");
              }
              if (puVar4 == (uint *)0x0) {
                iVar10 = -0x3fffff66;
              }
              else {
                FUN_1c00017ec((short *)local_48,(short *)puVar4);
                if ((*(char *)(puVar4 + 5) == '\x01') && (*(PVOID *)(puVar4 + 2) != (PVOID)0x0)) {
                  ExFreePoolWithTag(*(PVOID *)(puVar4 + 2),0);
                }
                ExFreePoolWithTag(puVar4,0);
              }
            }
            else {
              FUN_1c00017ec((short *)local_48,*(short **)(lVar1 + 0x68));
              iVar10 = 0;
            }
            psVar2 = *(short **)(*(longlong *)(param_1 + 0xf8) + 0x80);
            if (psVar2 == (short *)0x0) {
              puVar5 = (ushort *)FUN_1c0001720(0x18);
              puVar4 = P;
              if (puVar5 != (ushort *)0x0) {
                puVar4 = (uint *)FUN_1c000174c(puVar5,(undefined8 *)&DAT_1c0006138);
              }
              if (puVar4 == (uint *)0x0) {
                iVar10 = -0x3fffff66;
              }
              else {
                FUN_1c00017ec((short *)local_48,(short *)puVar4);
                if ((*(char *)(puVar4 + 5) == '\x01') && (*(PVOID *)(puVar4 + 2) != (PVOID)0x0)) {
                  ExFreePoolWithTag(*(PVOID *)(puVar4 + 2),0);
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
                P = (uint *)FUN_1c000174c(puVar5,(undefined8 *)L"Prod");
              }
              if (P == (uint *)0x0) {
                iVar10 = -0x3fffff66;
              }
              else {
                FUN_1c00017ec((short *)local_48,(short *)P);
                if ((*(char *)(P + 5) == '\x01') && (*(PVOID *)(P + 2) != (PVOID)0x0)) {
                  ExFreePoolWithTag(*(PVOID *)(P + 2),0);
                }
                ExFreePoolWithTag(P,0);
              }
            }
            else {
              FUN_1c00017ec((short *)local_48,psVar2);
            }
            uVar12 = local_48[0] & 0xffff;
            P = local_40;
            goto LAB_1c0002295;
          }
          if (param_3 != 8) goto LAB_1c000206a;
          puVar5 = *(ushort **)(lVar1 + 0x68);
        }
      }
      iVar10 = 0;
      if (puVar5 != (ushort *)0x0) {
        uVar12 = (uint)*puVar5;
        P = *(uint **)(puVar5 + 4);
        iVar10 = iVar9;
      }
      goto LAB_1c0002295;
    }
    cVar3 = FUN_1c0005734(lVar1,0x13,local_res8,'\0');
    if (cVar3 != '\0') {
      plVar6 = (longlong *)FUN_1c00055b4(*(longlong *)(param_1 + 0xf8),0x13);
      if (plVar6 == (longlong *)0x0) {
        sVar11 = 0;
      }
      else {
        sVar11 = *(short *)(*plVar6 + 4);
      }
      uVar7 = FUN_1c0004068(local_res8[0],sVar11,0);
      local_res8[0] = (uint)uVar7;
      P = local_res8;
LAB_1c0002060:
      uVar12 = 4;
      iVar10 = iVar9;
      goto LAB_1c0002295;
    }
  }
LAB_1c000206a:
  P = (uint *)0x0;
  iVar10 = -0x3ffffff0;
LAB_1c0002295:
  *param_7 = uVar12;
  if (param_6 < uVar12) {
    iVar10 = -0x3fffffdd;
  }
  if ((-1 < iVar10) && (P != (uint *)0x0)) {
    FUN_1c0005a40(param_5,(undefined8 *)P,(ulonglong)uVar12);
  }
  FUN_1c0001060(param_1);
  if (local_34 == '\x01') {
    if (local_40 != (uint *)0x0) {
      ExFreePoolWithTag(local_40,0);
      return iVar10;
    }
    return iVar10;
  }
  return iVar10;
}



undefined8 FUN_1c0002320(undefined8 param_1,undefined8 param_2,PRKEVENT param_3)

{
  KeSetEvent(param_3,0,'\0');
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
  PVOID pvVar5;
  void *pvVar6;
  undefined8 *puVar7;
  longlong *plVar8;
  longlong *plVar9;
  longlong *plVar10;
  undefined auStackY_88 [32];
  uint local_48 [2];
  ulonglong local_40;
  undefined4 local_38;
  ulonglong local_30;
  
  local_30 = DAT_1c0007000 ^ (ulonglong)auStackY_88;
  plVar9 = (longlong *)0x0;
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
    pvVar5 = ExAllocatePoolWithTag(0x200,local_40 & 0xffffffff,0x48746142);
    param_1[0x20f] = (longlong)pvVar5;
    if (pvVar5 != (PVOID)0x0) {
      uVar3 = FUN_1c00040b4(param_2,0xb0193,0,0,pvVar5,(undefined4)local_40,0);
      if ((uVar3 & 0xc0000000) != 0xc0000000) {
        pvVar5 = ExAllocatePoolWithTag(0x200,0x40,0x48746142);
        param_1[0x210] = (longlong)pvVar5;
        if (pvVar5 != (PVOID)0x0) {
          memset(pvVar5,0,0x40);
          uVar3 = HidP_GetCaps(param_1[0x20f],param_1[0x210]);
          if ((uVar3 & 0xc0000000) != 0xc0000000) {
            puVar1 = (undefined2 *)param_1[0x210];
            *(undefined2 *)(param_1 + 4) = puVar1[1];
            *(undefined2 *)((longlong)param_1 + 0x22) = *puVar1;
            local_48[0] = (uint)(ushort)puVar1[0x16];
            pvVar5 = ExAllocatePoolWithTag(0x200,(ulonglong)(ushort)puVar1[0x16] * 0x18,0x48746142);
            if (pvVar5 != (PVOID)0x0) {
              memset(pvVar5,0,(ulonglong)local_48[0] * 0x18);
              iVar4 = HidP_GetLinkCollectionNodes(pvVar5,local_48,param_1[0x20f]);
              if (iVar4 == 0x110000) {
                pvVar6 = FUN_1c00041d4(param_1[0x20f],param_1[0x210]);
                *param_1 = (longlong)pvVar6;
                if (pvVar6 != (void *)0x0) {
                  puVar7 = (undefined8 *)FUN_1c0001720(0x10);
                  plVar8 = plVar9;
                  if (puVar7 != (undefined8 *)0x0) {
                    plVar8 = FUN_1c00031a4(puVar7,(longlong)pvVar5,(ushort)local_48[0],-1);
                  }
                  if (plVar8 != (longlong *)0x0) {
                    param_1[5] = (longlong)plVar8;
                    bVar2 = true;
                    plVar10 = plVar9;
                    if (*(short *)(plVar8 + 1) != 0) {
                      do {
                        FUN_1c00035b8(*(longlong *)((longlong)plVar10 + *plVar8),param_1);
                        uVar3 = (int)plVar9 + 1;
                        plVar9 = (longlong *)(ulonglong)uVar3;
                        plVar10 = plVar10 + 1;
                      } while ((int)uVar3 < (int)(uint)*(ushort *)(plVar8 + 1));
                    }
                  }
                }
              }
              ExFreePoolWithTag(pvVar5,0);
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
  if ((PVOID)*param_1 != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)*param_1,0);
    *param_1 = 0;
  }
  if ((PVOID)param_1[0x210] != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)param_1[0x210],0);
    param_1[0x210] = 0;
  }
  if ((PVOID)param_1[0x20f] != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)param_1[0x20f],0);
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
  if ((PVOID)*param_1 != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)*param_1,0);
  }
  ExFreePoolWithTag(param_1,0);
  return param_1;
}



void FUN_1c0002a68(longlong *param_1)

{
  PVOID P;
  undefined8 *P_00;
  longlong lVar1;
  longlong lVar2;
  longlong *plVar3;
  
  P = (PVOID)*param_1;
  if (P != (PVOID)0x0) {
    if (*(PVOID *)((longlong)P + 0x18) != (PVOID)0x0) {
      ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x18),0);
      P = (PVOID)*param_1;
    }
    if (*(PVOID *)((longlong)P + 0x20) != (PVOID)0x0) {
      ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x20),0);
      P = (PVOID)*param_1;
    }
    if (*(PVOID *)((longlong)P + 0x40) != (PVOID)0x0) {
      ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x40),0);
      P = (PVOID)*param_1;
    }
    if (*(PVOID *)((longlong)P + 0x48) != (PVOID)0x0) {
      ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x48),0);
      P = (PVOID)*param_1;
    }
    if (*(PVOID *)((longlong)P + 0x68) != (PVOID)0x0) {
      ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x68),0);
      P = (PVOID)*param_1;
    }
    if (*(PVOID *)((longlong)P + 0x70) != (PVOID)0x0) {
      ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x70),0);
      P = (PVOID)*param_1;
    }
    ExFreePoolWithTag(P,0);
  }
  if ((longlong *)param_1[5] != (longlong *)0x0) {
    FUN_1c00029f4((longlong *)param_1[5]);
    param_1[5] = 0;
  }
  lVar2 = 0x100;
  plVar3 = param_1 + 6;
  lVar1 = 0x100;
  do {
    P_00 = (undefined8 *)*plVar3;
    if (P_00 != (undefined8 *)0x0) {
      if ((PVOID)*P_00 != (PVOID)0x0) {
        ExFreePoolWithTag((PVOID)*P_00,0);
        P_00 = (undefined8 *)*plVar3;
      }
      ExFreePoolWithTag(P_00,0);
      *plVar3 = 0;
    }
    plVar3 = plVar3 + 1;
    lVar1 = lVar1 + -1;
  } while (lVar1 != 0);
  if ((PVOID)param_1[0x106] != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)param_1[0x106],0);
    param_1[0x106] = 0;
  }
  plVar3 = param_1 + 0x107;
  do {
    if ((PVOID)*plVar3 != (PVOID)0x0) {
      ExFreePoolWithTag((PVOID)*plVar3,0);
      *plVar3 = 0;
    }
    plVar3 = plVar3 + 1;
    lVar2 = lVar2 + -1;
  } while (lVar2 != 0);
  if ((PVOID)param_1[0x20f] != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)param_1[0x20f],0);
  }
  if ((PVOID)param_1[0x210] != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)param_1[0x210],0);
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
  ushort uVar1;
  NTSTATUS NVar2;
  PVOID pvVar3;
  HANDLE local_res8;
  
  local_res8 = (HANDLE)0x0;
  if (*(longlong *)(param_1 + 0x830) == 0) {
    uVar1 = *(ushort *)(*(longlong *)(param_1 + 0x1080) + 4);
    if (uVar1 == 0) {
      return 0;
    }
    pvVar3 = ExAllocatePoolWithTag(0x200,(ulonglong)uVar1,0x48746142);
    *(PVOID *)(param_1 + 0x830) = pvVar3;
    if (pvVar3 == (PVOID)0x0) {
      return -0x3fffff66;
    }
  }
  KeInitializeEvent((PRKEVENT)(param_1 + 0x1048),NotificationEvent,'\0');
  NVar2 = PsCreateSystemThread
                    (&local_res8,0x1fffff,(POBJECT_ATTRIBUTES)0x0,(HANDLE)0x0,(PCLIENT_ID)0x0,
                     FUN_1c0002ea0,(PVOID)param_1);
  if (-1 < NVar2) {
    NVar2 = ObReferenceObjectByHandle
                      (local_res8,0x1fffff,(POBJECT_TYPE)0x0,'\0',(PVOID *)(param_1 + 0x1038),
                       (POBJECT_HANDLE_INFORMATION)0x0);
    if (NVar2 < 0) {
      *(undefined *)(param_1 + 0x1040) = 1;
    }
    else {
      ZwClose(local_res8);
    }
    return 0;
  }
  ExFreePoolWithTag(*(PVOID *)(param_1 + 0x830),0);
  *(undefined8 *)(param_1 + 0x830) = 0;
  return NVar2;
}



undefined8 FUN_1c0002e70(undefined8 param_1,undefined8 param_2,longlong param_3)

{
  KeSetEvent((PRKEVENT)(param_3 + 0x1048),0,'\0');
  return 0xc0000016;
}



void FUN_1c0002ea0(longlong param_1)

{
  longlong lVar1;
  longlong lVar2;
  longlong *plVar3;
  char cVar4;
  int iVar5;
  PIRP p_Var6;
  PMDL MemoryDescriptorList;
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
    p_Var6 = IoAllocateIrp(*(CCHAR *)(*(longlong *)(param_1 + 0x10) + 0x4c),'\0');
    *(PIRP *)(param_1 + 0x10a0) = p_Var6;
    if ((p_Var6 != (PIRP)0x0) &&
       (MemoryDescriptorList =
             IoAllocateMdl(*(PVOID *)(param_1 + 0x830),
                           (uint)*(ushort *)(*(longlong *)(param_1 + 0x1080) + 4),'\0','\0',
                           (PIRP)0x0), MemoryDescriptorList != (PMDL)0x0)) {
      MmProbeAndLockPages(MemoryDescriptorList,'\0',IoWriteAccess);
      uVar11 = 0;
      while( true ) {
        while( true ) {
          IoReuseIrp(*(PIRP *)(param_1 + 0x10a0),0);
          *(void **)(*(longlong *)(param_1 + 0x10a0) + 0x98) = SystemReserved1[0xf];
          *(PMDL *)(*(longlong *)(param_1 + 0x10a0) + 8) = MemoryDescriptorList;
          lVar2 = *(longlong *)(*(longlong *)(param_1 + 0x10a0) + 0xb8);
          *(code **)(lVar2 + -0x10) = FUN_1c0002e70;
          *(longlong *)(lVar2 + -8) = param_1;
          *(undefined *)(lVar2 + -0x45) = 0xe0;
          lVar2 = *(longlong *)(*(longlong *)(param_1 + 0x10a0) + 0xb8);
          *(undefined8 *)(lVar2 + -0x18) = *(undefined8 *)(param_1 + 0x1098);
          *(undefined *)(lVar2 + -0x48) = 3;
          *(uint *)(lVar2 + -0x40) = (uint)*(ushort *)(*(longlong *)(param_1 + 0x1080) + 4);
          *(undefined8 *)(lVar2 + -0x30) = 0;
          KeResetEvent((PRKEVENT)(param_1 + 0x1048));
          iVar5 = IofCallDriver(*(PDEVICE_OBJECT *)(param_1 + 0x10),*(PIRP *)(param_1 + 0x10a0));
          FUN_1c0001060(lVar1);
          if (iVar5 == 0x103) {
            KeWaitForSingleObject((PVOID)(param_1 + 0x1048),Executive,'\0','\0',(PLARGE_INTEGER)0x0)
            ;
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
      MmUnlockPages(MemoryDescriptorList);
      IoFreeMdl(MemoryDescriptorList);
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
  longlong *P;
  ushort uVar5;
  ulonglong uVar6;
  ushort uVar7;
  
  plVar2 = (longlong *)0x0;
  *param_1 = 0;
  uVar7 = 0;
  uVar6 = 0;
  *(undefined2 *)(param_1 + 1) = 0;
  uVar5 = 1;
  if (param_4 == -1) {
    plVar2 = (longlong *)ExAllocatePoolWithTag(0x200,8,0x48746142);
    if (plVar2 == (longlong *)0x0) {
      return param_1;
    }
    puVar3 = (undefined2 *)FUN_1c0001720(0x28);
    puVar4 = (undefined2 *)0x0;
    if (puVar3 != (undefined2 *)0x0) {
      puVar4 = FUN_1c0003508(puVar3,param_2,param_3,0);
    }
    *plVar2 = (longlong)puVar4;
    P = plVar2;
    uVar1 = uVar5;
    if (puVar4 == (undefined2 *)0x0) goto LAB_1c0003332;
  }
  else {
    uVar1 = 0;
    if (1 < param_3) {
      P = plVar2;
      do {
        uVar7 = (ushort)uVar6;
        plVar2 = P;
        if ((uint)*(ushort *)(param_2 + 4 + (ulonglong)uVar5 * 0x18) == (int)param_4) {
          plVar2 = (longlong *)ExAllocatePoolWithTag(0x200,uVar6 * 8 + 8,0x48746142);
          if (plVar2 == (longlong *)0x0) goto LAB_1c0003332;
          if (uVar7 != 0) {
            FUN_1c0005a40(plVar2,P,uVar6 * 8);
            ExFreePoolWithTag(P,0x48746142);
          }
          puVar3 = (undefined2 *)FUN_1c0001720(0x28);
          puVar4 = (undefined2 *)0x0;
          if (puVar3 != (undefined2 *)0x0) {
            puVar4 = FUN_1c0003508(puVar3,param_2,param_3,uVar5);
          }
          plVar2[uVar6] = (longlong)puVar4;
          P = plVar2;
          if (puVar4 == (undefined2 *)0x0) goto LAB_1c0003332;
          uVar6 = (ulonglong)(ushort)(uVar7 + 1);
        }
        uVar5 = uVar5 + 1;
        P = plVar2;
        uVar1 = (ushort)uVar6;
      } while (uVar5 < param_3);
    }
  }
  uVar7 = uVar1;
  *param_1 = plVar2;
  *(ushort *)(param_1 + 1) = uVar7;
  P = (longlong *)0x0;
LAB_1c0003332:
  if (P != (longlong *)0x0) {
    if (uVar7 != 0) {
      uVar6 = (ulonglong)uVar7;
      plVar2 = P;
      do {
        if (*plVar2 != 0) {
          FUN_1c0003398(*plVar2);
        }
        plVar2 = plVar2 + 1;
        uVar6 = uVar6 - 1;
      } while (uVar6 != 0);
    }
    ExFreePoolWithTag(P,0x48746142);
  }
  return param_1;
}



longlong FUN_1c0003398(longlong param_1)

{
  longlong *plVar1;
  undefined8 *P;
  PVOID P_00;
  ushort uVar2;
  
  plVar1 = *(longlong **)(param_1 + 8);
  if (plVar1 != (longlong *)0x0) {
    while (*(short *)(plVar1 + 1) != 0) {
      uVar2 = *(short *)(plVar1 + 1) - 1;
      *(ushort *)(plVar1 + 1) = uVar2;
      P = *(undefined8 **)(*plVar1 + (ulonglong)uVar2 * 8);
      if (P != (undefined8 *)0x0) {
        P_00 = (PVOID)*P;
        if (P_00 != (PVOID)0x0) {
          if (*(PVOID *)((longlong)P_00 + 0x18) != (PVOID)0x0) {
            ExFreePoolWithTag(*(PVOID *)((longlong)P_00 + 0x18),0);
            *(undefined8 *)((longlong)P_00 + 0x18) = 0;
          }
          ExFreePoolWithTag(P_00,0);
        }
        ExFreePoolWithTag(P,0);
      }
    }
    if ((PVOID)*plVar1 != (PVOID)0x0) {
      ExFreePoolWithTag((PVOID)*plVar1,0);
    }
    ExFreePoolWithTag(plVar1,0);
  }
  plVar1 = *(longlong **)(param_1 + 0x10);
  if (plVar1 != (longlong *)0x0) {
    FUN_1c00034a8(plVar1);
    ExFreePoolWithTag(plVar1,0);
  }
  ExFreePoolWithTag((PVOID)param_1,0);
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
  if ((PVOID)*param_1 != (PVOID)0x0) {
    ExFreePoolWithTag((PVOID)*param_1,0);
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
  PVOID P;
  undefined2 uVar3;
  ushort uVar4;
  ushort uVar5;
  uint uVar6;
  undefined8 uVar7;
  undefined8 *puVar8;
  uint *puVar9;
  undefined8 *puVar10;
  undefined8 *puVar11;
  longlong *P_00;
  int iVar12;
  ushort uVar13;
  undefined8 *puVar14;
  longlong *local_res8;
  
  local_res8 = (longlong *)0x0;
  uVar13 = 0;
  uVar7 = FUN_1c000234c(param_2,param_2,*(short *)(param_1 + 0x18),0,&local_res8);
  while (puVar11 = (undefined8 *)0x0, (char)uVar7 != '\0') {
    if (*(longlong *)(param_1 + 8) == 0) {
      puVar8 = (undefined8 *)FUN_1c0001720(0x10);
      puVar10 = puVar11;
      if (puVar8 != (undefined8 *)0x0) {
        *(undefined2 *)(puVar8 + 1) = 0;
        *puVar8 = 0;
        puVar10 = puVar8;
      }
      *(undefined8 **)(param_1 + 8) = puVar10;
      P_00 = local_res8;
      if (puVar10 == (undefined8 *)0x0) goto LAB_1c00038be;
    }
    puVar8 = (undefined8 *)FUN_1c0001720(0x20);
    P_00 = local_res8;
    puVar10 = puVar11;
    if (puVar8 != (undefined8 *)0x0) {
      iVar12 = *(int *)(local_res8 + 3);
      if (iVar12 == 1) {
LAB_1c00036a7:
        puVar14 = (undefined8 *)local_res8[2];
        *(undefined4 *)puVar8 = *(undefined4 *)((longlong)puVar14 + 0x24);
        *(undefined2 *)((longlong)puVar8 + 4) = *(undefined2 *)(puVar14 + 4);
        *(undefined4 *)(puVar8 + 1) = *(undefined4 *)(puVar14 + 5);
        *(undefined4 *)((longlong)puVar8 + 0xc) = *(undefined4 *)((longlong)puVar14 + 0x2c);
        *(undefined2 *)(puVar8 + 2) = *(undefined2 *)((longlong)puVar14 + 6);
        *(ushort *)((longlong)puVar8 + 0x12) = (ushort)*(byte *)((longlong)puVar14 + 2);
        *(undefined2 *)((longlong)puVar8 + 0x14) = *(undefined2 *)(puVar14 + 7);
        uVar3 = *(undefined2 *)puVar14;
LAB_1c00036e7:
        *(undefined2 *)((longlong)puVar8 + 0x16) = uVar3;
      }
      else {
        puVar14 = puVar11;
        if (iVar12 == 2) {
LAB_1c0003676:
          puVar11 = (undefined8 *)local_res8[1];
          *(undefined2 *)((longlong)puVar8 + 4) = 0;
          *(undefined4 *)puVar8 = 0;
          puVar8[1] = 0;
          *(undefined2 *)(puVar8 + 2) = *(undefined2 *)((longlong)puVar11 + 6);
          *(ushort *)((longlong)puVar8 + 0x12) = (ushort)*(byte *)((longlong)puVar11 + 2);
          *(undefined2 *)((longlong)puVar8 + 0x14) = *(undefined2 *)(puVar11 + 7);
          uVar3 = *(undefined2 *)puVar11;
          goto LAB_1c00036e7;
        }
        if (iVar12 == 3) goto LAB_1c00036a7;
        if (iVar12 == 4) goto LAB_1c0003676;
        if (iVar12 == 5) goto LAB_1c00036a7;
        if (iVar12 == 6) goto LAB_1c0003676;
      }
      puVar9 = (uint *)FUN_1c0001720(4);
      if (puVar9 == (uint *)0x0) {
        puVar9 = (uint *)0x0;
      }
      else {
        *puVar9 = *puVar9 & 0xffffff80;
      }
      puVar8[3] = puVar9;
      puVar10 = puVar8;
      if (puVar9 != (uint *)0x0) {
        if ((iVar12 == 4) || (iVar12 == 3)) {
          *puVar9 = *puVar9 | 0x20;
          puVar9 = (uint *)puVar8[3];
        }
        if ((iVar12 - 2U & 0xfffffffb) == 0) {
          bVar1 = *(byte *)((longlong)puVar11 + 4);
LAB_1c0003741:
          if ((bVar1 & 1) != 0) {
            *puVar9 = *puVar9 | 4;
          }
        }
        else if ((iVar12 - 1U & 0xfffffffb) == 0) {
          bVar1 = *(byte *)((longlong)puVar14 + 4);
          goto LAB_1c0003741;
        }
        if (iVar12 == 1) {
          if (*(char *)((longlong)puVar14 + 4) < '\0') {
            *(uint *)puVar8[3] = *(uint *)puVar8[3] | 0x40;
            goto LAB_1c000375a;
          }
LAB_1c0003798:
          puVar9 = (uint *)puVar8[3];
          uVar6 = *puVar9 & 0xfffffffd | 1;
LAB_1c00037a4:
          *puVar9 = uVar6;
        }
        else {
LAB_1c000375a:
          if (iVar12 == 2) {
            if (-1 < *(char *)((longlong)puVar11 + 4)) goto LAB_1c0003798;
            *(uint *)puVar8[3] = *(uint *)puVar8[3] | 0x40;
          }
          if (0 < iVar12) {
            if (iVar12 < 3) goto LAB_1c0003798;
            if (4 < iVar12) {
              if (iVar12 < 7) {
                *(uint *)puVar8[3] = *(uint *)puVar8[3] | 3;
              }
              goto LAB_1c00037a6;
            }
            puVar9 = (uint *)puVar8[3];
            uVar6 = *puVar9 & 0xfffffffe | 2;
            goto LAB_1c00037a4;
          }
        }
LAB_1c00037a6:
        *(uint *)puVar8[3] = *(uint *)puVar8[3] | 0x10;
      }
    }
    puVar11 = (undefined8 *)0x0;
    *P_00 = (longlong)puVar10;
    P_00[5] = (longlong)param_2;
    if (*(int *)(P_00 + 3) - 3U < 2) {
      uVar4 = 0;
      while( true ) {
        sVar2 = *(short *)((longlong)param_2 + (ulonglong)uVar4 * 2 + 0x10b8);
        uVar5 = uVar4;
        if (sVar2 == 0) break;
        if ((sVar2 == *(short *)((longlong)puVar10 + 0x12)) ||
           (uVar4 = uVar4 + 1, uVar5 = 0, 0xff < uVar4)) goto LAB_1c0003806;
      }
      *(short *)((longlong)param_2 + (ulonglong)uVar4 * 2 + 0x10b8) =
           *(short *)((longlong)puVar10 + 0x12);
LAB_1c0003806:
      puVar10 = (undefined8 *)param_2[(ulonglong)uVar5 + 6];
      if ((undefined8 *)param_2[(ulonglong)uVar5 + 6] == (undefined8 *)0x0) {
        puVar10 = (undefined8 *)FUN_1c0001720(0x10);
        if (puVar10 != (undefined8 *)0x0) {
          *(undefined2 *)(puVar10 + 1) = 0;
          *puVar10 = 0;
          puVar11 = puVar10;
        }
        param_2[(ulonglong)uVar5 + 6] = (longlong)puVar11;
        puVar10 = puVar11;
        if (puVar11 == (undefined8 *)0x0) goto LAB_1c00038be;
      }
      FUN_1c0003f80(puVar10,P_00);
    }
    uVar13 = uVar13 + 1;
    FUN_1c0003f80(*(undefined8 **)(param_1 + 8),P_00);
    local_res8 = (longlong *)0x0;
    uVar7 = FUN_1c000234c(param_2,P_00,*(short *)(param_1 + 0x18),uVar13,&local_res8);
  }
  P_00 = local_res8;
  if ((*(longlong *)(param_1 + 0x10) != 0) &&
     (iVar12 = 0, *(short *)(*(longlong *)(param_1 + 0x10) + 8) != 0)) {
    do {
      FUN_1c00035b8(*(longlong *)(**(longlong **)(param_1 + 0x10) + (longlong)puVar11),param_2);
      puVar11 = puVar11 + 1;
      iVar12 = iVar12 + 1;
      P_00 = local_res8;
    } while (iVar12 < (int)(uint)*(ushort *)(*(longlong *)(param_1 + 0x10) + 8));
  }
LAB_1c00038be:
  if (P_00 != (longlong *)0x0) {
    P = (PVOID)*P_00;
    if (P != (PVOID)0x0) {
      if (*(PVOID *)((longlong)P + 0x18) != (PVOID)0x0) {
        ExFreePoolWithTag(*(PVOID *)((longlong)P + 0x18),0);
        *(undefined8 *)((longlong)P + 0x18) = 0;
      }
      ExFreePoolWithTag(P,0);
    }
    ExFreePoolWithTag(P_00,0);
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
  ExFreePoolWithTag((PVOID)param_1,0);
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
  short *extraout_RAX;
  code *pcVar7;
  PVOID pvVar8;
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
      pvVar8 = ExAllocatePoolWithTag
                         (0x200,(ulonglong)*(ushort *)(*(longlong *)(param_1[5] + 0x1080) + 8) + 1,
                          0x48746142);
      *(PVOID *)(param_1[5] + 0x838 + uVar11 * 8) = pvVar8;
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
      in_RAX = (short *)ExAllocatePoolWithTag(0x200,(ulonglong)uVar5,0x48746142);
      if (in_RAX == (short *)0x0) goto LAB_1c0003a24;
      memset(in_RAX,0,(ulonglong)uVar5);
      lVar2 = param_1[5];
      iVar6 = HidP_GetUsages(2,*(undefined2 *)(*param_1 + 0x16),*(undefined2 *)(*param_1 + 0x10),
                             in_RAX,local_res10,*(undefined8 *)(lVar2 + 0x1078),
                             *(undefined8 *)(lVar2 + 0x838 + (ulonglong)bVar1 * 8),
                             *(undefined2 *)(*(longlong *)(lVar2 + 0x1080) + 8));
      if (iVar6 < 0) {
LAB_1c0003ade:
        ExFreePoolWithTag(in_RAX,0);
        in_RAX = extraout_RAX;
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
      in_RAX = (short *)ExAllocatePoolWithTag(0x200,(ulonglong)uVar5,0x48746142);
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
  undefined *P;
  short sVar3;
  ushort uVar4;
  undefined8 in_stack_ffffffffffffffc8;
  undefined4 uVar5;
  
  uVar5 = (undefined4)((ulonglong)in_stack_ffffffffffffffc8 >> 0x20);
  if (1 < *(int *)(param_1 + 3) - 3U) {
    if (*(int *)(param_1 + 3) - 5U < 2) {
      uVar4 = *(ushort *)(*(longlong *)(param_1[5] + 0x1080) + 6);
      sVar3 = 1;
    }
    else {
      sVar3 = 2;
      uVar4 = *(short *)(*(longlong *)(param_1[5] + 0x1080) + 8) + 1;
    }
    P = (undefined *)ExAllocatePoolWithTag(0x200,(ulonglong)uVar4 + 1,0x48746142);
    if (P != (undefined *)0x0) {
      *P = *(undefined *)(*param_1 + 0x12);
      lVar1 = *param_1;
      HidP_SetUsageValue(sVar3,*(undefined2 *)(lVar1 + 0x16),*(undefined2 *)(lVar1 + 0x10),
                         *(undefined2 *)(lVar1 + 0x14),CONCAT44(uVar5,param_2),
                         *(undefined8 *)(param_1[5] + 0x1078),P,uVar4 - 1);
      if (sVar3 == 1) {
        uVar2 = 0;
      }
      else {
        uVar2 = FUN_1c00040b4(*(undefined8 *)(param_1[5] + 0x10),0xb0191,P,(uint)uVar4,P,(uint)uVar4
                              ,param_1[5]);
      }
      ExFreePoolWithTag(P,0);
      return uVar2 == 0;
    }
  }
  return false;
}



void FUN_1c0003f80(undefined8 *param_1,longlong *param_2)

{
  undefined8 *P;
  PVOID P_00;
  undefined8 *puVar1;
  
  P = (undefined8 *)*param_1;
  puVar1 = (undefined8 *)
           ExAllocatePoolWithTag(0x200,(ulonglong)*(ushort *)(param_1 + 1) * 8 + 8,0x48746142);
  *param_1 = puVar1;
  if (puVar1 != (undefined8 *)0x0) {
    if (P != (undefined8 *)0x0) {
      FUN_1c0005a40(puVar1,P,(ulonglong)*(ushort *)(param_1 + 1) << 3);
      ExFreePoolWithTag(P,0);
      puVar1 = (undefined8 *)*param_1;
    }
    if (puVar1 != (undefined8 *)0x0) {
      puVar1[*(ushort *)(param_1 + 1)] = param_2;
      *(short *)(param_1 + 1) = *(short *)(param_1 + 1) + 1;
      return;
    }
  }
  *param_1 = P;
  if (param_2 != (longlong *)0x0) {
    P_00 = (PVOID)*param_2;
    if (P_00 != (PVOID)0x0) {
      if (*(PVOID *)((longlong)P_00 + 0x18) != (PVOID)0x0) {
        ExFreePoolWithTag(*(PVOID *)((longlong)P_00 + 0x18),0);
        *(undefined8 *)((longlong)P_00 + 0x18) = 0;
      }
      ExFreePoolWithTag(P_00,0);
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



uint FUN_1c00040b4(PDEVICE_OBJECT param_1,ULONG param_2,PVOID param_3,ULONG param_4,PVOID param_5,
                  ULONG param_6,longlong param_7)

{
  uint uVar1;
  PIRP Irp;
  _union_329 local_38;
  undefined8 uStack_30;
  _KEVENT local_28;
  
  local_38.Pointer = (PVOID)0x0;
  uStack_30 = 0;
  KeInitializeEvent(&local_28,NotificationEvent,'\0');
  Irp = IoBuildDeviceIoControlRequest
                  (param_2,param_1,param_3,param_4,param_5,param_6,'\0',&local_28,
                   (PIO_STATUS_BLOCK)&local_38);
  if (Irp == (PIRP)0x0) {
    local_38.Status = 0xc0000017;
  }
  else {
    if (param_7 != 0) {
      (Irp->Tail).Overlay.field3_0x30.field1_0x10.CurrentStackLocation[-1].FileObject =
           *(PFILE_OBJECT *)(param_7 + 0x1098);
    }
    uVar1 = IofCallDriver(param_1,Irp);
    if (uVar1 == 0x103) {
      KeWaitForSingleObject(&local_28,Executive,'\0','\0',(PLARGE_INTEGER)0x0);
    }
    else if ((uVar1 & 0xc0000000) == 0xc0000000) {
      return uVar1;
    }
  }
  return local_38.Status;
}



void * FUN_1c00041d4(undefined8 param_1,longlong param_2)

{
  ushort *puVar1;
  ushort *puVar2;
  PVOID _Dst;
  PVOID _Dst_00;
  PVOID pvVar3;
  
  pvVar3 = (PVOID)0x0;
  _Dst = ExAllocatePoolWithTag(0x200,0x78,0x48746142);
  if (_Dst == (PVOID)0x0) {
    return (void *)0x0;
  }
  memset(_Dst,0,0x78);
  puVar1 = (ushort *)(param_2 + 0x2e);
  _Dst_00 = pvVar3;
  if (*puVar1 != 0) {
    _Dst_00 = ExAllocatePoolWithTag(0x200,(ulonglong)*puVar1 * 0x48,0x48746142);
    *(PVOID *)((longlong)_Dst + 0x18) = _Dst_00;
    if (_Dst_00 == (PVOID)0x0) goto LAB_1c00044e8;
    memset(_Dst_00,0,(ulonglong)*puVar1 * 0x48);
  }
  puVar2 = (ushort *)(param_2 + 0x30);
  if (*puVar2 != 0) {
    pvVar3 = ExAllocatePoolWithTag(0x200,(ulonglong)*puVar2 * 0x48,0x48746142);
    *(PVOID *)((longlong)_Dst + 0x20) = pvVar3;
    if (pvVar3 == (PVOID)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
  }
  if (_Dst_00 != (PVOID)0x0) {
    HidP_GetButtonCaps(0,_Dst_00,puVar1,param_1);
  }
  if (pvVar3 != (PVOID)0x0) {
    HidP_GetValueCaps(0,pvVar3,puVar2,param_1);
  }
  puVar1 = (ushort *)(param_2 + 0x34);
  if (*puVar1 != 0) {
    pvVar3 = ExAllocatePoolWithTag(0x200,(ulonglong)*puVar1 * 0x48,0x48746142);
    *(PVOID *)((longlong)_Dst + 0x40) = pvVar3;
    if (pvVar3 == (PVOID)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar1 * 0x48);
    HidP_GetButtonCaps(1,pvVar3,puVar1,param_1);
  }
  puVar1 = (ushort *)(param_2 + 0x36);
  if (*puVar1 != 0) {
    pvVar3 = ExAllocatePoolWithTag(0x200,(ulonglong)*puVar1 * 0x48,0x48746142);
    *(PVOID *)((longlong)_Dst + 0x48) = pvVar3;
    if (pvVar3 == (PVOID)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar1 * 0x48);
    HidP_GetValueCaps(1,pvVar3,puVar1,param_1);
  }
  puVar2 = (ushort *)(param_2 + 0x3a);
  if (*puVar2 != 0) {
    pvVar3 = ExAllocatePoolWithTag(0x200,(ulonglong)*puVar2 * 0x48,0x48746142);
    *(PVOID *)((longlong)_Dst + 0x68) = pvVar3;
    if (pvVar3 == (PVOID)0x0) goto LAB_1c00044e8;
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
    HidP_GetButtonCaps(2,pvVar3,puVar2,param_1);
  }
  puVar2 = (ushort *)(param_2 + 0x3c);
  if (*puVar2 == 0) {
    return _Dst;
  }
  pvVar3 = ExAllocatePoolWithTag(0x200,(ulonglong)*puVar2 * 0x48,0x48746142);
  *(PVOID *)((longlong)_Dst + 0x70) = pvVar3;
  if (pvVar3 != (PVOID)0x0) {
    memset(pvVar3,0,(ulonglong)*puVar1 * 0x48);
    memset(pvVar3,0,(ulonglong)*puVar2 * 0x48);
    HidP_GetValueCaps(2,pvVar3,puVar2,param_1);
    return _Dst;
  }
LAB_1c00044e8:
  if (*(PVOID *)((longlong)_Dst + 0x18) != (PVOID)0x0) {
    ExFreePoolWithTag(*(PVOID *)((longlong)_Dst + 0x18),0);
  }
  if (*(PVOID *)((longlong)_Dst + 0x40) != (PVOID)0x0) {
    ExFreePoolWithTag(*(PVOID *)((longlong)_Dst + 0x40),0);
  }
  if (*(PVOID *)((longlong)_Dst + 0x68) != (PVOID)0x0) {
    ExFreePoolWithTag(*(PVOID *)((longlong)_Dst + 0x68),0);
  }
  if (*(PVOID *)((longlong)_Dst + 0x20) != (PVOID)0x0) {
    ExFreePoolWithTag(*(PVOID *)((longlong)_Dst + 0x20),0);
  }
  if (*(PVOID *)((longlong)_Dst + 0x48) != (PVOID)0x0) {
    ExFreePoolWithTag(*(PVOID *)((longlong)_Dst + 0x48),0);
  }
  if (*(PVOID *)((longlong)_Dst + 0x70) != (PVOID)0x0) {
    ExFreePoolWithTag(*(PVOID *)((longlong)_Dst + 0x70),0);
  }
  ExFreePoolWithTag(_Dst,0);
  return (void *)0x0;
}



uint FUN_1c00045b0(longlong param_1,ulonglong param_2)

{
  longlong lVar1;
  char cVar2;
  NTSTATUS NVar3;
  uint uVar4;
  int iVar5;
  PWSTR pWVar6;
  PWSTR pWVar7;
  undefined8 uVar8;
  PWSTR pWVar9;
  longlong lVar10;
  PWSTR pWVar11;
  uint unaff_EDI;
  bool bVar12;
  HANDLE local_res8;
  ulonglong local_res10;
  _UNICODE_STRING local_e8;
  _OBJECT_ATTRIBUTES local_d8;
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
  _union_329 local_48;
  undefined8 uStack_40;
  
  lVar1 = *(longlong *)(param_1 + 0x40);
  local_res10 = param_2;
  memset(&local_a8,0,0x58);
  pWVar11 = (PWSTR)0x0;
  local_e8.Length = 0;
  local_e8.MaximumLength = 0;
  local_e8._4_4_ = 0;
  local_e8.Buffer = (PWSTR)0x0;
  local_res10 = local_res10 & 0xffffffff00000000;
  local_d8.Length = 0;
  local_d8._4_4_ = 0;
  local_d8.RootDirectory = (HANDLE)0x0;
  local_res8 = (HANDLE)0x0;
  local_d8.ObjectName = (_UNICODE_STRING *)0x0;
  local_d8.Attributes = 0;
  local_d8._28_4_ = 0;
  local_d8.SecurityDescriptor = (PVOID)0x0;
  local_d8.SecurityQualityOfService = (PVOID)0x0;
  local_48.Pointer = (PVOID)0x0;
  uStack_40 = 0;
  NVar3 = IoGetDeviceProperty(*(PDEVICE_OBJECT *)(lVar1 + 0xd8),
                              DevicePropertyPhysicalDeviceObjectName,0,(PVOID)0x0,
                              (PULONG)&local_res10);
  if ((NVar3 != -0x3fffffdd) ||
     (pWVar6 = (PWSTR)ExAllocatePoolWithTag(0x200,local_res10 & 0xffffffff,0x48746142),
     pWVar6 == (PWSTR)0x0)) goto LAB_1c0004a26;
  uVar4 = IoGetDeviceProperty(*(PDEVICE_OBJECT *)(lVar1 + 0xd8),
                              DevicePropertyPhysicalDeviceObjectName,(ULONG)local_res10,pWVar6,
                              (PULONG)&local_res10);
  pWVar7 = pWVar11;
  if ((uVar4 & 0xc0000000) == 0xc0000000) {
LAB_1c00049e5:
    if (pWVar6 != (PWSTR)0x0) {
      ExFreePoolWithTag(pWVar6,0);
      pWVar11 = (PWSTR)0x0;
    }
LAB_1c00049fb:
    if (pWVar7 == (PWSTR)0x0) goto LAB_1c0004a26;
    FUN_1c0002a68((longlong *)pWVar7);
    ExFreePoolWithTag(pWVar7,0);
  }
  else {
    local_e8.MaximumLength = (short)local_res10;
    local_e8.Length = (short)local_res10 - 2;
    *(void **)(lVar1 + 0x128) = SystemReserved1[0xf];
    local_d8.ObjectName = &local_e8;
    local_d8.Length = 0x30;
    local_d8.RootDirectory = (HANDLE)0x0;
    local_d8.Attributes = 0x240;
    local_d8.SecurityDescriptor = (PVOID)0x0;
    local_d8.SecurityQualityOfService = (PVOID)0x0;
    local_e8.Buffer = pWVar6;
    uVar4 = ZwOpenFile(&local_res8,0x1f01ff,&local_d8,(PIO_STATUS_BLOCK)&local_48,3,0x40);
    ExFreePoolWithTag(pWVar6,0);
    if (-1 < (int)uVar4) {
      uVar4 = ObReferenceObjectByHandle
                        (local_res8,0,*(POBJECT_TYPE *)IoFileObjectType_exref,'\0',
                         (PVOID *)(lVar1 + 0xf0),(POBJECT_HANDLE_INFORMATION)0x0);
      ZwClose(local_res8);
    }
    *(undefined8 *)(lVar1 + 0x128) = 0;
    if ((uVar4 & 0xc0000000) == 0xc0000000) {
      return unaff_EDI;
    }
    pWVar6 = (PWSTR)FUN_1c0001720(0x12b8);
    if (pWVar6 != (PWSTR)0x0) {
      pWVar9 = pWVar6 + 0x85c;
      lVar10 = 0x100;
      pWVar7 = pWVar6 + 0x41c;
      do {
        pWVar7[-0x404] = L'\0';
        pWVar7[-0x403] = L'\0';
        pWVar7[-0x402] = L'\0';
        pWVar7[-0x401] = L'\0';
        pWVar7[0] = L'\0';
        pWVar7[1] = L'\0';
        pWVar7[2] = L'\0';
        pWVar7[3] = L'\0';
        pWVar7 = pWVar7 + 4;
        *pWVar9 = L'\0';
        pWVar9 = pWVar9 + 1;
        lVar10 = lVar10 + -1;
      } while (lVar10 != 0);
      pWVar6[0x81c] = L'\0';
      pWVar6[0x81d] = L'\0';
      pWVar6[0x81e] = L'\0';
      pWVar6[0x81f] = L'\0';
      pWVar6[0x418] = L'\0';
      pWVar6[0x419] = L'\0';
      pWVar6[0x41a] = L'\0';
      pWVar6[0x41b] = L'\0';
      pWVar6[0x844] = L'\0';
      pWVar6[0x845] = L'\0';
      pWVar6[0x846] = L'\0';
      pWVar6[0x847] = L'\0';
      pWVar6[0] = L'\0';
      pWVar6[1] = L'\0';
      pWVar6[2] = L'\0';
      pWVar6[3] = L'\0';
      pWVar6[0x14] = L'\0';
      pWVar6[0x15] = L'\0';
      pWVar6[0x16] = L'\0';
      pWVar6[0x17] = L'\0';
      pWVar6[0x83c] = L'\0';
      pWVar6[0x83d] = L'\0';
      pWVar6[0x83e] = L'\0';
      pWVar6[0x83f] = L'\0';
      pWVar6[0x840] = L'\0';
      pWVar6[0x841] = L'\0';
      pWVar6[0x842] = L'\0';
      pWVar6[0x843] = L'\0';
      *(undefined *)(pWVar6 + 0x820) = 0;
      pWVar7 = pWVar6;
    }
    if (pWVar7 == (PWSTR)0x0) goto LAB_1c0004a26;
    *(longlong *)(pWVar7 + 0x84c) = *(longlong *)(lVar1 + 0xf0);
    *(longlong *)(pWVar7 + 8) = *(longlong *)(lVar1 + 0xe8);
    *(longlong *)(pWVar7 + 4) = *(longlong *)(lVar1 + 0xe0);
    pWVar7[0x850] = L'\0';
    pWVar7[0x851] = L'\0';
    pWVar7[0x852] = L'\0';
    pWVar7[0x853] = L'\0';
    cVar2 = FUN_1c0002700((longlong *)pWVar7,*(undefined8 *)(lVar1 + 0xd8));
    if (cVar2 == '\0') goto LAB_1c00049fb;
    pWVar6 = pWVar11;
    if ((pWVar7[0x10] != L'\x84') || (pWVar7[0x11] != L'\x04')) goto LAB_1c00049e5;
    pWVar6 = (PWSTR)FUN_1c0001720(0x90);
    if (pWVar6 != (PWSTR)0x0) {
      pWVar6[0x10] = L'\0';
      pWVar6[0x11] = L'\0';
      pWVar6[0x12] = L'\0';
      pWVar6[0x13] = L'\0';
      pWVar6[0x14] = L'\0';
      pWVar6[0x15] = L'\0';
      pWVar6[0x16] = L'\0';
      pWVar6[0x17] = L'\0';
      pWVar6[0x18] = L'\0';
      pWVar6[0x19] = L'\0';
      pWVar6[0x1a] = L'\0';
      pWVar6[0x1b] = L'\0';
      pWVar6[0x1c] = L'\0';
      pWVar6[0x1d] = L'\0';
      pWVar6[0x1e] = L'\0';
      pWVar6[0x1f] = L'\0';
      pWVar6[0x20] = L'\0';
      pWVar6[0x21] = L'\0';
      pWVar6[0x22] = L'\0';
      pWVar6[0x23] = L'\0';
      pWVar6[0x24] = L'\0';
      pWVar6[0x25] = L'\0';
      pWVar6[0x26] = L'\0';
      pWVar6[0x27] = L'\0';
      pWVar6[0x28] = L'\0';
      pWVar6[0x29] = L'\0';
      DAT_1c0007080 = DAT_1c0007080 + L'\x01';
      pWVar6[0] = L'\0';
      pWVar6[1] = L'\0';
      pWVar6[2] = L'\0';
      pWVar6[3] = L'\0';
      pWVar6[0x30] = DAT_1c0007080;
      pWVar6[0xc] = L'\0';
      pWVar6[0xd] = L'\0';
      pWVar6[0xe] = L'\0';
      pWVar6[0xf] = L'\0';
      *(undefined *)((longlong)pWVar6 + 0x11) = 0;
      pWVar6[0x34] = L'\0';
      pWVar6[0x35] = L'\0';
      pWVar6[0x36] = L'\0';
      pWVar6[0x37] = L'\0';
      pWVar6[0x38] = L'\0';
      pWVar6[0x39] = L'\0';
      pWVar6[0x3a] = L'\0';
      pWVar6[0x3b] = L'\0';
      pWVar6[0x3c] = L'\0';
      pWVar6[0x3d] = L'\0';
      pWVar6[0x3e] = L'\0';
      pWVar6[0x3f] = L'\0';
      pWVar6[0x40] = L'\0';
      pWVar6[0x41] = L'\0';
      pWVar6[0x42] = L'\0';
      pWVar6[0x43] = L'\0';
      pWVar6[4] = L'\0';
      pWVar6[5] = L'\0';
      pWVar6[6] = L'\0';
      pWVar6[7] = L'\0';
      pWVar11 = pWVar6;
    }
    if (pWVar11 == (PWSTR)0x0) goto LAB_1c00049fb;
    *(PWSTR *)(pWVar11 + 4) = pWVar7;
    uVar8 = FUN_1c0004de4((longlong)pWVar11);
    if ((char)uVar8 != '\0') {
      local_a8 = 0x10001;
      local_98 = FUN_1c0001b20;
      local_90 = FUN_1c0001d80;
      local_88 = FUN_1c0001710;
      local_80 = FUN_1c0001ce0;
      local_78 = FUN_1c0001b70;
      local_70 = FUN_1c0001cc0;
      local_68 = *(undefined8 *)(lVar1 + 0xd8);
      local_60 = 0;
      *(code **)(*(longlong *)(pWVar11 + 4) + 0x1088) = FUN_1c0001a50;
      *(longlong *)(*(longlong *)(pWVar11 + 4) + 0x1090) = lVar1;
      *(PWSTR *)(lVar1 + 0xf8) = pWVar11;
      *(undefined4 *)(lVar1 + 0x158) = 1;
      *(undefined *)(lVar1 + 0x178) = 0;
      local_a0 = lVar1;
      local_58 = param_1;
      KeInitializeEvent((PRKEVENT)(lVar1 + 0x160),SynchronizationEvent,'\0');
      iVar5 = BatteryClassInitializeDevice(&local_a8,*(undefined8 *)(lVar1 + 0xf8));
      if (-1 < iVar5) {
        FUN_1c0002d30(*(longlong *)(*(longlong *)(lVar1 + 0xf8) + 8));
      }
      goto LAB_1c0004a26;
    }
  }
  if (pWVar11 != (PWSTR)0x0) {
    FUN_1c0004a74((longlong)pWVar11);
  }
LAB_1c0004a26:
  LOCK();
  bVar12 = *(int *)(lVar1 + 0x198) == 0;
  if (bVar12) {
    *(int *)(lVar1 + 0x198) = 1;
  }
  UNLOCK();
  if (bVar12) {
    KeSetEvent((PRKEVENT)(lVar1 + 0x180),0,'\0');
  }
  return unaff_EDI;
}



longlong FUN_1c0004a74(longlong param_1)

{
  longlong *P;
  PVOID pvVar1;
  
  P = *(longlong **)(param_1 + 8);
  if (P != (longlong *)0x0) {
    FUN_1c0002a68(P);
    ExFreePoolWithTag(P,0);
    *(undefined8 *)(param_1 + 8) = 0;
  }
  pvVar1 = *(PVOID *)(param_1 + 0x68);
  if (pvVar1 != (PVOID)0x0) {
    if ((*(char *)((longlong)pvVar1 + 0x14) == '\x01') &&
       (*(PVOID *)((longlong)pvVar1 + 8) != (PVOID)0x0)) {
      ExFreePoolWithTag(*(PVOID *)((longlong)pvVar1 + 8),0);
    }
    ExFreePoolWithTag(pvVar1,0);
    *(undefined8 *)(param_1 + 0x68) = 0;
  }
  pvVar1 = *(PVOID *)(param_1 + 0x70);
  if (pvVar1 != (PVOID)0x0) {
    if ((*(char *)((longlong)pvVar1 + 0x14) == '\x01') &&
       (*(PVOID *)((longlong)pvVar1 + 8) != (PVOID)0x0)) {
      ExFreePoolWithTag(*(PVOID *)((longlong)pvVar1 + 8),0);
    }
    ExFreePoolWithTag(pvVar1,0);
    *(undefined8 *)(param_1 + 0x70) = 0;
  }
  pvVar1 = *(PVOID *)(param_1 + 0x78);
  if (pvVar1 != (PVOID)0x0) {
    if ((*(char *)((longlong)pvVar1 + 0x14) == '\x01') &&
       (*(PVOID *)((longlong)pvVar1 + 8) != (PVOID)0x0)) {
      ExFreePoolWithTag(*(PVOID *)((longlong)pvVar1 + 8),0);
    }
    ExFreePoolWithTag(pvVar1,0);
    *(undefined8 *)(param_1 + 0x78) = 0;
  }
  pvVar1 = *(PVOID *)(param_1 + 0x80);
  if (pvVar1 != (PVOID)0x0) {
    if ((*(char *)((longlong)pvVar1 + 0x14) == '\x01') &&
       (*(PVOID *)((longlong)pvVar1 + 8) != (PVOID)0x0)) {
      ExFreePoolWithTag(*(PVOID *)((longlong)pvVar1 + 8),0);
    }
    ExFreePoolWithTag(pvVar1,0);
    *(undefined8 *)(param_1 + 0x80) = 0;
  }
  ExFreePoolWithTag((PVOID)param_1,0);
  return param_1;
}



undefined8 FUN_1c0004bc4(longlong param_1)

{
  int *piVar1;
  int iVar2;
  longlong lVar3;
  PIRP p_Var4;
  PVOID Object;
  longlong lVar5;
  char cVar6;
  longlong *plVar7;
  
  lVar3 = *(longlong *)(param_1 + 0x40);
  cVar6 = FUN_1c0001008(lVar3);
  if (cVar6 == '\0') {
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
    KeWaitForSingleObject((PVOID)(lVar3 + 0x160),Executive,'\0','\0',(PLARGE_INTEGER)0x0);
  }
  plVar7 = *(longlong **)(lVar3 + 0xf8);
  if ((plVar7 != (longlong *)0x0) && (*plVar7 != 0)) {
    BatteryClassUnload();
    plVar7 = *(longlong **)(lVar3 + 0xf8);
  }
  if (plVar7 != (longlong *)0x0) {
    if ((plVar7[1] != 0) && (p_Var4 = *(PIRP *)(plVar7[1] + 0x10a0), p_Var4 != (PIRP)0x0)) {
      IoCancelIrp(p_Var4);
      plVar7 = *(longlong **)(lVar3 + 0xf8);
    }
    if (((plVar7 != (longlong *)0x0) && (plVar7[1] != 0)) &&
       (Object = *(PVOID *)(plVar7[1] + 0x1038), Object != (PVOID)0x0)) {
      KeWaitForSingleObject(Object,Executive,'\0','\0',(PLARGE_INTEGER)0x0);
      ObfDereferenceObject(*(PVOID *)(*(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8) + 0x1038));
      *(undefined8 *)(*(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8) + 0x1038) = 0;
      plVar7 = *(longlong **)(lVar3 + 0xf8);
      goto LAB_1c0004cf7;
    }
  }
  if (((plVar7 != (longlong *)0x0) && (plVar7[1] != 0)) && (*(char *)(plVar7[1] + 0x1040) != '\0'))
  {
    return 0xc0000001;
  }
LAB_1c0004cf7:
  if (plVar7 != (longlong *)0x0) {
    if ((plVar7[1] != 0) && (p_Var4 = *(PIRP *)(plVar7[1] + 0x10a0), p_Var4 != (PIRP)0x0)) {
      IoFreeIrp(p_Var4);
      *(undefined8 *)(*(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8) + 0x10a0) = 0;
      plVar7 = *(longlong **)(lVar3 + 0xf8);
    }
    if (plVar7 != (longlong *)0x0) {
      FUN_1c0005734((longlong)plVar7,0xc,(undefined4 *)(lVar3 + 0x108),'\x01');
    }
  }
  if (*(PVOID *)(lVar3 + 0xf0) != (PVOID)0x0) {
    ObfDereferenceObject(*(PVOID *)(lVar3 + 0xf0));
    if ((*(longlong *)(lVar3 + 0xf8) != 0) &&
       (lVar5 = *(longlong *)(*(longlong *)(lVar3 + 0xf8) + 8), lVar5 != 0)) {
      *(undefined8 *)(lVar5 + 0x1098) = 0;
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
    if ((*(char *)(puVar5 + 10) == '\x01') && (*(PVOID *)(puVar5 + 4) != (PVOID)0x0)) {
      ExFreePoolWithTag(*(PVOID *)(puVar5 + 4),0);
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
  short *P;
  undefined2 *puVar7;
  longlong *plVar8;
  undefined8 *P_00;
  undefined8 uVar9;
  ushort *puVar10;
  ushort *puVar11;
  undefined4 local_res18 [2];
  
  P_00 = (undefined8 *)0x0;
  puVar10 = (ushort *)0x0;
  puVar11 = (ushort *)0x0;
  P = (short *)FUN_1c0001720(0x18);
  sVar5 = DAT_1c0007016;
  sVar4 = DAT_1c0007014;
  if (P == (short *)0x0) {
    P = (short *)0x0;
  }
  else {
    P[4] = 0;
    P[5] = 0;
    P[6] = 0;
    P[7] = 0;
    P[8] = 0;
    P[9] = 0;
    P[10] = 0;
    P[0xb] = 0;
    *P = sVar4;
    P[1] = sVar5;
  }
  if (P != (short *)0x0) {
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
    *(undefined2 **)(P + 8) = puVar7;
    if (puVar7 != (undefined2 *)0x0) {
      puVar7 = (undefined2 *)FUN_1c0001720(0x18);
      if (puVar7 == (undefined2 *)0x0) {
        puVar7 = (undefined2 *)0x0;
      }
      else {
        uVar1 = (&DAT_1c0007012)[(longlong)param_2 * 2];
        uVar2 = (&DAT_1c0007010)[(longlong)param_2 * 2];
        *(undefined8 *)(puVar7 + 4) = 0;
        *(undefined8 *)(puVar7 + 8) = 0;
        *puVar7 = uVar2;
        puVar7[1] = uVar1;
      }
      *(undefined2 **)(*(longlong *)(P + 8) + 0x10) = puVar7;
      if (*(longlong *)(*(longlong *)(P + 8) + 0x10) != 0) {
        plVar8 = (longlong *)FUN_1c0002c44(*(longlong *)(param_1 + 8),P);
        if (plVar8 != (longlong *)0x0) {
          P_00 = (undefined8 *)ExAllocatePoolWithTag(0x200,0x100,0x48746142);
          puVar10 = puVar11;
          if (P_00 != (undefined8 *)0x0) {
            uVar9 = FUN_1c0003970(plVar8);
            if ((char)uVar9 != '\0') {
              local_res18[0] = *(undefined4 *)(plVar8 + 4);
              uVar6 = FUN_1c00040b4(*(undefined8 *)(plVar8[5] + 0x10),0xb01e2,local_res18,4,P_00,
                                    0x100,plVar8[5]);
              if (-1 < (int)uVar6) {
                puVar11 = (ushort *)FUN_1c0001720(0x18);
                if (puVar11 != (ushort *)0x0) {
                  puVar10 = FUN_1c000174c(puVar11,P_00);
                }
              }
            }
          }
        }
      }
    }
    lVar3 = *(longlong *)(P + 8);
    P[8] = 0;
    P[9] = 0;
    P[10] = 0;
    P[0xb] = 0;
    if (lVar3 != 0) {
      FUN_1c000392c(lVar3);
    }
    ExFreePoolWithTag(P,0);
    if (P_00 != (undefined8 *)0x0) {
      ExFreePoolWithTag(P_00,0);
    }
  }
  return puVar10;
}



longlong FUN_1c00055b4(longlong param_1,uint param_2)

{
  undefined2 uVar1;
  undefined2 uVar2;
  longlong lVar3;
  short sVar4;
  short sVar5;
  short *P;
  undefined2 *puVar6;
  undefined2 *puVar7;
  longlong lVar8;
  
  lVar8 = 0;
  P = (short *)FUN_1c0001720(0x18);
  sVar5 = DAT_1c0007016;
  sVar4 = DAT_1c0007014;
  if (P == (short *)0x0) {
    P = (short *)0x0;
  }
  else {
    P[4] = 0;
    P[5] = 0;
    P[6] = 0;
    P[7] = 0;
    P[8] = 0;
    P[9] = 0;
    P[10] = 0;
    P[0xb] = 0;
    *P = sVar4;
    P[1] = sVar5;
  }
  if (P == (short *)0x0) {
    return 0;
  }
  puVar6 = (undefined2 *)FUN_1c0001720(0x18);
  uVar2 = DAT_1c000701a;
  uVar1 = DAT_1c0007018;
  if (puVar6 == (undefined2 *)0x0) {
    puVar6 = (undefined2 *)0x0;
  }
  else {
    *(undefined8 *)(puVar6 + 4) = 0;
    *(undefined8 *)(puVar6 + 8) = 0;
    *puVar6 = uVar1;
    puVar6[1] = uVar2;
  }
  *(undefined2 **)(P + 8) = puVar6;
  if (puVar6 != (undefined2 *)0x0) {
    puVar7 = puVar6;
    if ((param_2 < 0x1c) && ((0x801c010U >> (param_2 & 0x1f) & 1) != 0)) {
      puVar7 = (undefined2 *)FUN_1c0001720(0x18);
      uVar2 = DAT_1c0007012;
      uVar1 = DAT_1c0007010;
      if (puVar7 == (undefined2 *)0x0) {
        puVar7 = (undefined2 *)0x0;
      }
      else {
        *(undefined8 *)(puVar7 + 4) = 0;
        *(undefined8 *)(puVar7 + 8) = 0;
        *puVar7 = uVar1;
        puVar7[1] = uVar2;
      }
      *(undefined2 **)(puVar6 + 8) = puVar7;
      if (puVar7 == (undefined2 *)0x0) goto LAB_1c00056eb;
    }
    puVar6 = (undefined2 *)FUN_1c0001720(0x18);
    if (puVar6 == (undefined2 *)0x0) {
      puVar6 = (undefined2 *)0x0;
    }
    else {
      uVar1 = (&DAT_1c0007012)[(longlong)(int)param_2 * 2];
      uVar2 = (&DAT_1c0007010)[(longlong)(int)param_2 * 2];
      *(undefined8 *)(puVar6 + 4) = 0;
      *(undefined8 *)(puVar6 + 8) = 0;
      *puVar6 = uVar2;
      puVar6[1] = uVar1;
    }
    *(undefined2 **)(puVar7 + 8) = puVar6;
    if (puVar6 != (undefined2 *)0x0) {
      lVar8 = FUN_1c0002c44(*(longlong *)(param_1 + 8),P);
    }
  }
LAB_1c00056eb:
  lVar3 = *(longlong *)(P + 8);
  P[8] = 0;
  P[9] = 0;
  P[10] = 0;
  P[0xb] = 0;
  if (lVar3 != 0) {
    FUN_1c000392c(lVar3);
  }
  ExFreePoolWithTag(P,0);
  return lVar8;
}



char FUN_1c0005734(longlong param_1,uint param_2,undefined4 *param_3,char param_4)

{
  undefined2 uVar1;
  undefined2 uVar2;
  longlong lVar3;
  short sVar4;
  short sVar5;
  char cVar6;
  short *P;
  undefined2 *puVar7;
  undefined2 *puVar8;
  longlong *plVar9;
  undefined8 uVar10;
  
  cVar6 = '\0';
  P = (short *)FUN_1c0001720(0x18);
  sVar5 = DAT_1c0007016;
  sVar4 = DAT_1c0007014;
  if (P == (short *)0x0) {
    P = (short *)0x0;
  }
  else {
    P[4] = 0;
    P[5] = 0;
    P[6] = 0;
    P[7] = 0;
    P[8] = 0;
    P[9] = 0;
    P[10] = 0;
    P[0xb] = 0;
    *P = sVar4;
    P[1] = sVar5;
  }
  if (P == (short *)0x0) {
    return '\0';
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
  *(undefined2 **)(P + 8) = puVar7;
  if (puVar7 != (undefined2 *)0x0) {
    puVar8 = puVar7;
    if ((param_2 < 0x1c) && ((0x8018110U >> (param_2 & 0x1f) & 1) != 0)) {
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
      if (puVar8 == (undefined2 *)0x0) goto LAB_1c00058b3;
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
    if ((puVar7 != (undefined2 *)0x0) &&
       (plVar9 = (longlong *)FUN_1c0002c44(*(longlong *)(param_1 + 8),P), plVar9 != (longlong *)0x0)
       ) {
      if (param_4 == '\0') {
        uVar10 = FUN_1c0003970(plVar9);
        cVar6 = (char)uVar10;
        if (cVar6 != '\0') {
          *param_3 = *(undefined4 *)(plVar9 + 4);
        }
      }
      else {
        cVar6 = FUN_1c0003e40(plVar9,*param_3);
      }
    }
  }
LAB_1c00058b3:
  lVar3 = *(longlong *)(P + 8);
  P[8] = 0;
  P[9] = 0;
  P[10] = 0;
  P[0xb] = 0;
  if (lVar3 != 0) {
    FUN_1c000392c(lVar3);
  }
  ExFreePoolWithTag(P,0);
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
    _DAT_1c0007008 = ~DAT_1c0007000;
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