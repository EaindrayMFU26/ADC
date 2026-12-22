# ADC single conversion (polling)

Reads one analog input once a second by starting a single conversion and polling for the result, then converts
it to volts.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| ADC | ADC1 channel 1, 10-bit, single conversion, 3-cycle sampling time |
| Pin | PA1 (analog input, 0 to 3.3 V) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

Every second the main loop calls `HAL_ADC_Start()`, waits up to 5 ms with `HAL_ADC_PollForConversion()`, reads
`adc_value` with `HAL_ADC_GetValue()`, stops the ADC and computes `voltage = adc_value × 3.3 / 1024`.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect a voltage between 0 and 3.3 V to PA1, for example the middle pin of a potentiometer between 3V and GND.
3. Build, debug, and add `adc_value` and `voltage` to Live Expressions.

The other ADC exercises build on this one:
[continuous mode](https://github.com/EaindrayMFU26/ADC_single-conv-continuous-mode),
[interrupt](https://github.com/EaindrayMFU26/ADC_single-conv-continuous_interrupt) and
[DMA with three channels](https://github.com/EaindrayMFU26/ADC_single_continuous_conv_DMA).
