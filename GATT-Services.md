| Name | UUID | Type | Data | Description |
|---|---|---|---|---|
| Base UUID |  |  |  |  |
| Reflow946 service | 3b6e3d9c-c83e-ce81-9541-eec900024609 |  |  |  |
| Temperature characteristic | 0x2A1F | Notify | 2 bytes | Measured temperature from thermocouple<br>* uint16_t - temperature in 1/10 degree Celcius |
| Target characteristic | 3b6e3d9c-c83e-ce81-9541-eec902024609 | Read/Write | 2 bytes | Target temperature<br>* unt16_t - temperature in 1/10 degree Celcius |
| ~AC half freq characteristic~ | 3b6e3d9c-c83e-ce81-9541-eec903024609 |  |  | deprecated |
| ~Output duty cycle characteristic~ | 3b6e3d9c-c83e-ce81-9541-eec904024609 |  |  | deprecated |
| Reflow profile characteristic | 3b6e3d9c-c83e-ce81-9541-eec905024609 | Read/Write | Max 20 bytes | Reflow profile<br>* uint16_t - duration in seconds<br>* uint16_t - target temperature in degree Celcius |