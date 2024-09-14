# Browan MerryIoT V1

## Specifications

| Name               | Value           |
|--------------------|-----------------|
| CPU                | Rockchip RK3566 |
| System Memory      | 4GB             |
| Onboard eMMC Flash | 32GB            |
| SD Card Slot       | yes             |
| Wi-Fi              | yes             |
| Bluetooth          | yes             |
| LoRa Module        | SX1301          |
| LEDs               | individual      |
| Pair Button        | ADC             |

## Peripherals

| Name                      | Value                       |
|---------------------------|-----------------------------|
| Platform                  | panther-x2                  |
| ECC_I2C_BUS               | 1                           |
| ECC_ADDRESS               | 0x60                        |
| ECC_SLOT                  | 1                           |
| LORA_RESET_GPIO           | 120                         |
| LORA_POWER_GPIO           | 129                         |
| LORA_SPI_DEV              | /dev/spidev3.0              |
| LORA_READY_LED            | led-status                  |
| PAIR_BUTTON_IIO           | iio:device0/in_voltage0_raw |
| PAIR_BUTTON_IIO_THRESHOLD | 500                         |
| PAIR_LED                  | led-wifi                    |
| NET_LED                   | eth-led                     |
| EMMC_DEV                  | /dev/mmcblk0                |

## Supported Features

| Feature              | Supported | Remarks |
|----------------------|-----------|---------|
| Running from eMMC    | yes       |         |
| Running from SD card | yes       |         |
| Ethernet             | yes       |         |
| Wi-Fi                | yes       |         |
| Bluetooth            | yes       |         |
| LoRa                 | yes       |         |
| ECC                  | yes       |         |
| LEDs                 | yes       |         |
| Pairing Button       | yes       |         |

## Installing CrankkOS

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/panther-x2/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/panther-x2/latest_beta_info.json

Download the OS image for this platform, extract it and flash it on an SD card. Insert the SD card in the slot and boot the device. Feel free to run it off the SD card or transfer it to eMMC using the following command:

    toemmc /dev/mmcblk0

If, for any reason, you want to flash the OS image directly to eMMC, you can follow the instructions from [[Flashing Rockchip Devices]]. You will need the [`rk356x_spl_loader_ddr1056_v1.10.111.bin`](files/rk356x_spl_loader_ddr1056_v1.10.111.bin) bootloader file.
