# Linxdot LD1001

## Specifications

| Name               | Value           |
|--------------------|-----------------|
| CPU                | Rockchip RK3566 |
| System Memory      | 2GB             |
| Onboard eMMC Flash | 32GB            |
| SD Card Slot       | no              |
| Wi-Fi              | yes             |
| Bluetooth          | yes             |
| LoRa Module        | SX1302          |
| LEDs               | individual      |
| Pair Button        | ADC             |

## Peripherals

| Name                      | Value                       |
|---------------------------|-----------------------------|
| Platform                  | linxdot-ld1001              |
| ECC_I2C_BUS               | 5                           |
| ECC_ADDRESS               | 0x60                        |
| ECC_SLOT                  | 1                           |
| LORA_RESET_GPIO           | 15,17                       |
| LORA_POWER_GPIO           | 23                          |
| LORA_SPI_DEV              | /dev/spidev0.0              |
| LORA_READY_LED            | work-led1                   |
| PAIR_BUTTON_IIO           | iio:device0/in_voltage0_raw |
| PAIR_BUTTON_IIO_THRESHOLD | 500                         |
| PAIR_LED                  | work-led2                   |
| EMMC_DEV                  | /dev/mmcblk1                |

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
| LEDs                 | yes       |         |
| Pairing Button       | yes       |         |

## Installing CrankkOS

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/linxdot-ld1001/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/linxdot-ld1001/latest_beta_info.json

Follow instructions from [[Flashing Rockchip Devices]]. You will need the [`rk356x_spl_loader_ddr1056_v1.10.111.bin`](files/rk356x_spl_loader_ddr1056_v1.10.111.bin) bootloader file.
