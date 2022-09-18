## Base service

| Name | UUID | Type | Data | Description |
|---|---|---|---|---|
| Temperature Celcius characteristic | 0x2A1F | Read | 2 bytes | Internal temperature from ESP32<br>* uint16_t - temperature in 1/10 degree Celcius |

## Reflow946 service

| Name | UUID | Type | Data | Description |
|---|---|---|---|---|
| Reflow946 service | 946c0200-ca89-a45f-6829-45990a88c1de |  |  |  |
| Temperature characteristic | 946c0201-ca89-a45f-6829-45990a88c1de | Notify | 2 bytes | Measured temperature from thermocouple<br>* uint16_t - temperature in 1/10 degree Celcius |
| Target characteristic | 946c0202-ca89-a45f-6829-45990a88c1de | Read/Write | 2 bytes | Target temperature<br>* unt16_t - temperature in 1/10 degree Celcius |
| ~AC half freq characteristic~ | 946c0203-ca89-a45f-6829-45990a88c1de |  |  | deprecated |
| ~Output duty cycle characteristic~ | 946c0204-ca89-a45f-6829-45990a88c1de |  |  | deprecated |
| Reflow profile characteristic | 946c0205-ca89-a45f-6829-45990a88c1de | Read/Write | Max 20 bytes | Reflow profile<br>* uint16_t - duration in seconds<br>* uint16_t - target temperature in degree Celcius |
| NVS reflow profile characteristic | 946c0206-ca89-a45f-6829-45990a88c1de | Read/Write | Max 20 bytes | Stored reflow profile<br>* uint16_t - duration in seconds<br>* uint16_t - target temperature in degree Celcius |



