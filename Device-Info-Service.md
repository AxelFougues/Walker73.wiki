# DEVICE INFO SERVICE

Service UUID: 0000180a-0000-1000-8000-00805f9b34fb

## Characteristics

| Name                                           | UUID                                 | Description                                          | Read  | Write | Notify | Indicate |
| :--------------------------------------------- | :----------------------------------- | :--------------------------------------------------- | :---: | :---: | :----: | :------: |
| UUID_DEVICE_INFO_MANUFACTURER_CHARACTERISTIC   | 00002a29-0000-1000-8000-00805f9b34fb | Gets device manufacturer name [string]               |   Y   |   N   |    N   |    N     |
| UUID_DEVICE_INFO_HARDWARE_CHARACTERISTIC       | 00002a27-0000-1000-8000-00805f9b34fb | Hardware Revision [string]                           |   Y   |   N   |    N   |    N     |
| UUID_DEVICE_INFO_FIRMWARE_CHARACTERISTIC       | 00002a26-0000-1000-8000-00805f9b34fb | Firmware Revision [string]                           |   Y   |   N   |    N   |    N     |
| UUID_DEVICE_INFO_SOFTWARE_CHARACTERISTIC       | 00002a28-0000-1000-8000-00805f9b34fb | Software Revision [string]                           |   Y   |   N   |    N   |    N     |


## Usecase

The device info service provides information about the manufacturer and revisions.

