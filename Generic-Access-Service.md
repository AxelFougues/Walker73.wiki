# GENERIC ACCESS SERVICE

Service UUID: 00001800-0000-1000-8000-00805f9b34fb

## Characteristics

| Name                                           | UUID                                 | Description                                          | Read  | Write | Notify | Indicate |
| :--------------------------------------------- | :----------------------------------- | :--------------------------------------------------- | :---: | :---: | :----: | :------: |
| UUID_GENERIC_ACCESS_NAME_CHARACTERISTIC        | 00002a00-0000-1000-8000-00805f9b34fb | Gets device name [string]                            |   Y   |   N   |    N   |    N     |
| UUID_GENERIC_ACCESS_APPEARANCE_CHARACTERISTIC  | 00002a01-0000-1000-8000-00805f9b34fb | A generic category: "Cycling"                        |   Y   |   N   |    N   |    N     |
| UUID_GENERIC_ACCESS_PPCP_CHARACTERISTIC        | 00002a04-0000-1000-8000-00805f9b34fb | Peripheral Preferred Connection Parameters           |   Y   |   N   |    N   |    N     |
| UUID_GENERIC_ACCESS_CAR_CHARACTERISTIC         | 00002aa6-0000-1000-8000-00805f9b34fb | Central Address Resolution: "Supported"              |   Y   |   N   |    N   |    N     |


## Usecase

The generic access service is used to retrieve basic BLE device information.

