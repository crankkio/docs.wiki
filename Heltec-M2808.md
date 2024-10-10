# Heltec M2808

## Specifications

| Name               | Value           |
|--------------------|-----------------|
| CPU                | Rockchip RK3328 |
| System Memory      | 2GB             |
| Onboard eMMC Flash | 32GB            |
| SD Card Slot       | no              |
| Wi-Fi              | yes             |
| Bluetooth          | yes             |
| LoRa Module        | SX1302          |
| LEDs               | ?               |
| Pair Button        | ADC             |

## Peripherals

| Name                      | Value                       |
|---------------------------|-----------------------------|
| Platform                  | heltec-m2808                |
| ECC_I2C_BUS               | 1                           |
| ECC_ADDRESS               | 0x60                        |
| ECC_SLOT                  | 1                           |
| LORA_RESET_GPIO           | 2                           |
| LORA_SPI_DEV              | /dev/spidev32766.0          |
| LORA_READY_LED_GPIO       | 86                          |
| PAIR_BUTTON_IIO           | iio:device0/in_voltage0_raw |
| PAIR_BUTTON_IIO_THRESHOLD | 500                         |
| PAIR_LED_GPIO             | 81                          |
| NET_LED_GPIO              | 80                          |
| EMMC_DEV                  | /dev/mmcblk2                |
| FAN_GPIO (unused)         | 84                          |
| orange LED GPIO (unused)  | 85                          |

## Supported Features

| Feature              | Supported | Remarks |
|----------------------|-----------|---------|
| Running from eMMC    | yes       |         |
| Running from SD card | N/A       |         |
| Ethernet             | yes       |         |
| Wi-Fi                | yes       |         |
| Bluetooth            | yes       |         |
| LoRa                 | yes       |         |
| ECC                  | yes       |         |
| LEDs                 | no        |         |
| Pairing Button       | yes       |         |

## Installing CrankkOS

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/heltec-m2808/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/heltec-m2808/latest_beta_info.json

Download the OS image for this platform, extract it and follow the instructions from [[Flashing Rockchip Devices]]. You will need the [`rk3328_loader_ddr333_v1.16.250.bin`](files/rk3328_loader_ddr333_v1.16.250.bin) bootloader file.
