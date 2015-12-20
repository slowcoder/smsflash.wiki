# SMSFlash

This project is an attempt at creating an OSS/OSHW Sega Master System flash-cartridge, which can also be used for bus-tracing.

For ease of use, an STM32F429 MCU was chosen, even though this could probably be done more efficiently using an FPGA, or cheaper with a smaller MCU. The 429 should be plenty fast enough, and it has ample ROM/RAM to make ones life easy.

Current state:
* Hardware has been built, and basic bringup of it has been done.
* Software is running, but right now it's only blinking some LEDs as proof-of-life.

![SMSFlash - Prototype PCB #3](https://lh3.googleusercontent.com/fg8MCUlmXMSDL_0g3a3igYUHJoTB_HioJMoqKk2kqh2Ed37LmsUP1XMSFUq_KJEyvbpFPne0iuggWClxsEPYrX2yEFszw0oXNKeqozL-sAnxqB6twp6Uyk8JwmS1CZDoXdjC2DxYA5mPDwnmRFu-q8RUBlHyjIRxrK1vpo54GSbOR-fgooYn6mefpj6ovSZkjNmx5-Q4ts-LAaeiRd9GF2y2Mlp-E5zRrh7ylEvncqWz2_IM717tjFMOt_zfZkTDEN5jw-xg5lcE5BtgPsvEgUepZMHAzfc63ix1N2TYtzRjovnAPipi6UgJ6nfQI8gCxXuUD49A47QOcIMvXU2f2LQPl1PLvdZimXIiyxHwj5JR31WLM4mcDYNpN2M5XcHpRTSfolzZgH5852O9vDN4CeT4sr0263jfyXhAftO4hDV8WnhA11WyDnX1GZqM6HRYtF6GQhOY18cM1ki2m-YXYndEqNcXhQKLi-Jc4NRNjBUuVFvMAt6iElaEUheWnAGQr2Djm3zWnYwz0uihEGv9eRK-kRqXWKnDKVz70EhC-4_Ozdz2cp-4kBx4134wpxFb8m87=w1232-h912-no)
