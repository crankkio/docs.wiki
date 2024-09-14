# Bobcat G280

## Board Layout

![](images/bobcat-g280-layout.png)

## Specifications

| Name               | Value         |
|--------------------|---------------|
| CPU                | Rockchip PX30 |
| System Memory      | 1GB           |
| Onboard eMMC Flash | 64GB          |
| SD Card Slot       | yes           |
| Wi-Fi              | yes           |
| Bluetooth          | yes           |
| LoRa Module        | SX1301        |
| LEDs               | RGB GPIO      |
| Pair Button        | GPIO          |

## Peripherals

| Name             | Value          |
|------------------|----------------|
| Platform         | bobcat-g280    |
| ECC_I2C_BUS      | 1              |
| ECC_ADDRESS      | 0x60           |
| ECC_SLOT         | 1              |
| LORA_RESET_GPIO  | 104            |
| LORA_POWER_GPIO  | 103            |
| LORA_SPI_DEV     | /dev/spidev1.0 |
| PAIR_BUTTON_GPIO | 10             |
| HAS_RGB_LED      | true           |
| RGB_LED_R_GPIO   | 44             |
| RGB_LED_G_GPIO   | 45             |
| RGB_LED_B_GPIO   | 47             |
| EMMC_DEV         | /dev/mmcblk2   |
| SDCARD_DEV       | /dev/mmcblk0   |

## Supported Features

| Feature              | Supported | Remarks |
|----------------------|:---------:|---------|
| Running from eMMC    |    yes    |         |
| Running from SD card |    yes    |         |
| Ethernet             |    yes    |         |
| Wi-Fi                |    yes    |         |
| Bluetooth            |    yes    |         |
| LoRa                 |    yes    |         |
| ECC                  |    yes    |         |
| LEDs                 |    yes    |         |
| Pairing Button       |    yes    |         |

## Installing CrankkOS

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/bobcat-g280/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/bobcat-g280/latest_beta_info.json

This device will boot CrankkOS from an SD card without any kind of tweaks or adjustments. Feel free to run it off the SD card or transfer it to eMMC using the following command:

    toemmc /dev/mmcblk2

If you encounter issues booting CrankkOS from the SD card or for whatever other reason you want to manually flash your eMMC, see [[Flashing Rockchip Devices]]. You will need the [`px30_loader_v1.14.120.bin`](files/px30_loader_v1.14.120.bin) bootloader file.