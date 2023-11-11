# METRICS SERVICE

Service UUID: 00001554-1212-efde-1523-785feabcd123

## Characteristics

| Name                                           | UUID                                 | Description                                          | Read  | Write | Notify | Indicate |
| :----------------------------------------| :----------------------------------- | :--------------------------------------------------- | :---: | :---: | :----: | :------: |
| UUID_CHARACTERISTIC_REGISTER_ID                | 00001564-1212-efde-1523-785feabcd123 | Register a notification id for reading               |   Y   |   Y   |    N   |    N     |
| UUID_CHARACTERISTIC_REGISTER                   | 0000155f-1212-efde-1523-785feabcd123 | Read last registered notification                    |   Y   |   Y   |    N   |    N     |
| UUID_CHARACTERISTIC_REGISTER_NOTIFIER          | 0000155e-1212-efde-1523-785feabcd123 | Subscribe to all notifications                       |   Y   |   N   |    Y   |    N     |

## Usecase

The metrics service is used to retrieve data about the bike and be notified when the data changes.

Subscribe to ```UUID_CHARACTERISTIC_REGISTER_NOTIFIER``` to receive notifications when values change.

Write a 2-byte identifier to ```UUID_CHARACTERISTIC_REGISTER_ID``` and then read ```UUID_CHARACTERISTIC_REGISTER``` to get the data at any time.

Values can be changed by writing to ```UUID_CHARACTERISTIC_REGISTER```.

## Known register & notification IDs

|  Name                    |  ID 0 |  ID 1 | Data 2     | Data 3     | Data 4     | Data 5     | Data 6     | Data 7     | Data 8    | Data 9    |
| :----------------------- | :---: | :---: | :--------: | :--------: | :--------: | :--------: | :--------: | :--------: | :-------: | :-------: |
| MOTION                   |  0x02 | 0x01  | **WSPEED** | **WSPEED** | 0x00       | 0x00       | 0x00       | 0x00       | 0x00      | 0x00      |
| TOTAL                    |  0x02 | 0x02  | 0x00       | 0x4E (1)   | 0x00       | 0x00       | **TOTAL**  | **TOTAL**  | 0x00      | 0x00      |
| RIDE                     |  0x02 | 0x03  | **CADENCE**| **CADENCE**| Unknown    | Unknown    | Unknown    | 0x00       | **RANGE** | **RANGE** |
| SETTINGS                 |  0x03 | 0x00  | **ASSIST** | **WALK**   | **LIGHT**  | **MODE**   | 0x00       | 0x00       | 0x00      | 0x00      |
| POWER                    |  0x04 | 0x01  | Unknown    | 0x00       | 0x00       | **CAMP**   | **CAMP**   | 0x00       | 0x00      | 0x00      |

- WSPEED : UInt16, wheel speed (km/h) ~= ```WSPEED / 100```
- CADENCE : UInt16, pedal RPM ~=  ```0.2189381 * PSPEED```
- TOTAL : UInt16, total (km) ~= ```TOTAL / 10```
- ASSIST : pedal assist level (0-4)
- WALK : walk (push along) assist (0/90?)
- LIGHT : headlight on (1/0)
- MODE : riding power mode (0-7)
- RANGE : remaining range from battery in km
- CAMP : UInt16, charging current (A) ~= ```CAMP / 1000```

> (1) Flickers between 0x4E and 0x4D when motor is running

## Known register only IDs

These were found by brute-force registering ids (0x00 0x00 to 0x09 0x09). 

Only the following ones returned a corresponding register. 

While 0x00 0x00 seems to contain some data the rest seem empty.

| Name                     |  ID 0 |  ID 1 | Data 2     | Data 3     | Data 4     | Data 5     | Data 6     | Data 7     | Data 8    | Data 9    |
| :----------------------- | :---: | :---: | :--------: | :--------: | :--------: | :--------: | :--------: | :--------: | :-------: | :-------: |
| Unknown                  |  0x00 | 0x00  | 0x00       | 0x01       | 0x07       | 0x00       | 0x00       | 0x00       | 0x00      | 0x00      |
| Unknown                  |  0x00 | 0x01  | 0x00       | 0x00       | 0x00       | 0x00       | 0x00       | 0x00       | 0x00      | 0x00      |
|                          |  ...  | ...   |            |            |            |            |            |            |           |           |
| Unknown                  |  0x00 | 0x06  | 0x00       | 0x00       | 0x00       | 0x00       | 0x00       | 0x00       | 0x00      | 0x00      |


## Known writable IDs

New writable IDs were found brute-force writing ```UUID_CHARACTERISTIC_REGISTER``` with IDs (0x00 0x00 to 0x00 0xFF) and all data bytes at 0x00. Listed IDs produce a 3-0 notification when written:

|  Name                   |  ID 0 |  ID 1 | Data 2     | Data 3     | Data 4     | Data 5     | Data 6     | Data 7     | Data 8    | Data 9    |
| :---------------------- | :---: | :---: | :--------: | :--------: | :--------: | :--------: | :--------: | :--------: | :-------: | :-------: |
| SETTINGS WRITE          |  0x00 | 0xD1  | **LIGHT**  | **ASSIST** | **MODE**   | ignored    | ignored    | ignored    | ignored   | ignored   |
| Unknown                 |  0x00 | 0x13  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x26  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x3A  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x4C  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x5F  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x73  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x86  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0x99  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0xAC  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0xBF  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0xE4  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |
| Unknown                 |  0x00 | 0xF7  | Unknown    |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown   |  Unknown  |  Unknown  |


## Values

### Riding Modes

| MODE  |NAME      |EU/US  | Max assist| Max power| Throttle | Description    |
| :---: | :------: | :---: | :--------:| :------: | :------: | :------------- |
|0      |CLASS1    |US     | 32.2km/h  | 750W     | NO       |                |
|1      |CLASS2    |US     | 32.2km/h  | 750W     | YES      |                |
|2      |CLASS3    |US     | 45km/h    | 750W     | NO       |                |
|3      |OFF_ROAD  |US     | MAX       | MAX      | YES      |                |
|4      |EPAC      |EU     | 25km/h    | 250W     | NO       | EU default     |
|5      |250W      |EU     | 35km/h    | 250W     | NO       |                |
|6      |850W      |EU     | 45km/h    | 850W     | NO       |                |
|7      |OFF_ROAD  |EU     | MAX       | MAX      | YES      |                |
|8+     |-         |-      | 0km/h     | 0W       | NO       |Unimplemented   |

### PAS/Assist Levels

| ASSIST|NAME      |Assist level  | Description    |
| :---: | :------: | :----------: | :------------- |
|0      |PAS0      |0%            |                |
|1      |PAS1      |25%           |                |
|2      |PAS2      |50%           |                |
|3      |PAS3      |75%           |                |
|4+     |PAS4      |100%          |                |
|5+     |-         |0%            |Unimplemented   |
