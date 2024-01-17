# ⚠️ **This wiki has moved to [https://sites.google.com/view/super73-reverse-engineering/documentation](https://sites.google.com/view/super73-reverse-engineering/documentation).** ⚠️





# Services

- [Metrics Service](https://github.com/AxelFougues/Walker73/wiki/Metrics-Service)

- [Device Info Service](https://github.com/AxelFougues/Walker73/wiki/Device-Info-Service)

- [Generic Access Service](https://github.com/AxelFougues/Walker73/wiki/Generic-Access-Service)

- [Generic Attribute Service](https://github.com/AxelFougues/Walker73/wiki/Generic-Attribute-Service)

- [Secure DFU Service](https://github.com/AxelFougues/Walker73/wiki/Secure-DFU-Service)

- [Security Service](https://github.com/AxelFougues/Walker73/wiki/Security-Service)

- [Unknown Service](https://github.com/AxelFougues/Walker73/wiki/Unknown-Service)

# Relevant Bike Info

## Ride Modes
| ID       |NAME      |EU/US  | Max assist| Max power| Throttle | Description    |
| :------: | :------: | :---: | :--------:| :------: | :------: | :------------- |
|0x00      |CLASS1    |US     | 32.2km/h  | 750W     | NO       |                |
|0x01      |CLASS2    |US     | 32.2km/h  | 750W     | YES      |                |
|0x02      |CLASS3    |US     | 45km/h    | 750W     | NO       |                |
|0x03      |OFF_ROAD  |US     | MAX       | MAX      | YES      |                |
|0x04      |EPAC      |EU     | 25km/h    | 250W     | NO       | EU default     |
|0x05      |250W      |EU     | 35km/h    | 250W     | NO       |                |
|0x06      |850W      |EU     | 45km/h    | 850W     | NO       |                |
|0x07      |OFF_ROAD  |EU     | MAX       | MAX      | YES      |                |
|0x08+     |-         |-      | 0km/h     | 0W       | NO       |Unimplemented   |

Both EU and US modes work on all bikes.

## PAS/Assist Levels

| ID       |NAME      |Assist level  | Description    |
| :------: | :------: | :----------: | :------------- |
|0x00      |PAS0      |0%            |                |
|0x01      |PAS1      |25%           |                |
|0x02      |PAS2      |50%           |                |
|0x03      |PAS3      |75%           |                |
|0x04      |PAS4      |100%          |                |
|0x05+     |-         |0%            |Unimplemented   |

## Time out

The bike will turn off after ~16 minutes of inactivity.

Counted as activity:

- Throttle input (if enabled)

Not counted as activity:

- Light toggle
- PAS level change
- Wheel spin (1s @ 1km/h)
- Pedal spin (no PAS, < 20km/h)


