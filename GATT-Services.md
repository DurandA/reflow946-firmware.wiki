| Name | UUID | Type | Data | Description |
|---|---|---|---|---|
| Base UUID |  |  |  |  |
| Reflow946 service |  |  |  |  |
| Temperature characteristic |  | Notify | 2 bytes | Measured temperature from thermocouple<br>* uint16_t - temperature in decidegree Celcius |
| Target characteristic |  | Read/Write | 2 bytes | Target temperature<br>* unt16_t - temperature in decidegree Celcius |
| AC half freq characteristic |  |  |  | deprecated |
| Output duty cycle characteristic |  |  |  | deprecated |
| Reflow profile characteristic |  | Read/Write | Max 20 bytes | Reflow profile<br>* uint16_t - duration in seconds<br>* uint16_t - target temperature in decidegree Celcius |