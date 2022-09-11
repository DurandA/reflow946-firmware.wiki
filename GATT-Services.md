| Name | UUID | Type | Data | Description |
|---|---|---|---|---|
| Base UUID |  |  |  |  |
| Reflow946 service | b0470200-ca89-a45f-6829-45990a88c1de |  |  |  |
| Temperature characteristic | 0x2A1F | Notify | 2 bytes | Measured temperature from thermocouple<br>* uint16_t - temperature in 1/10 degree Celcius |
| Target characteristic | b0470202-ca89-a45f-6829-45990a88c1de | Read/Write | 2 bytes | Target temperature<br>* unt16_t - temperature in 1/10 degree Celcius |
| ~AC half freq characteristic~ | b0470203-ca89-a45f-6829-45990a88c1de |  |  | deprecated |
| ~Output duty cycle characteristic~ | b0470204-ca89-a45f-6829-45990a88c1de |  |  | deprecated |
| Reflow profile characteristic | b0470204-ca89-a45f-6829-45990a88c1de | Read/Write | Max 20 bytes | Reflow profile<br>* uint16_t - duration in seconds<br>* uint16_t - target temperature in degree Celcius |
| NVS reflow profile characteristic | b0470204-ca89-a45f-6829-45990a88c1de | Read/Write | Max 20 bytes | Stored reflow profile<br>* uint16_t - duration in seconds<br>* uint16_t - target temperature in degree Celcius |