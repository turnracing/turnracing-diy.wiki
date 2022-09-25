Here are some controller board recommendations,

### Controller Board List
Name | Pin Count | ADCs | Software | Link | Datasheet
--- | --- | --- | --- | --- | ---
Zero Delay Joystick | 16 | N/A | N/A | Amazon, Ali Express, eBay | 
Arduino Pro Micro | 18 | 9 | [SimHub](https://www.simhubdash.com/) |  Amazon, Ali Express, eBay | 
STM32 Blue Pill | 30 | 8 | [FreeJoy](https://github.com/FreeJoy-Team/FreeJoy) |  [Amazon](https://www.amazon.com/gp/product/B07VKSVM21/), [Ali Express](https://www.aliexpress.com/item/32277017474.html), eBay | https://stm32-base.org/boards/STM32F103C8T6-Blue-Pill.html
Pi Pico/RP2040 | 26 | 3 (4 with RP2040) | CircuitPython/Arduino | https://www.raspberrypi.com/products/raspberry-pi-pico/ | https://www.raspberrypi.com/products/raspberry-pi-pico/
Leo Bodnar | | | | 

Note: STM32 Blue Pill's that work, especially with FreeJoy, are pretty tricky to find, there are some things that you must check! The chip must be **STM32F103C8T6** and the R10 USB D+ pull-up resistor must be 1.5kOhm. If you are unsure please use the links in the table above or ask on our Discord.