# Bobcat G285

## Board Layout

![](images/bobcat-g285-layout.png)

## Specifications

| Name               | Value           |
|--------------------|-----------------|
| CPU                | Rockchip RK3566 |
| System Memory      | 2GB             |
| Onboard eMMC Flash | 64GB            |
| SD Card Slot       | yes             |
| Wi-Fi              | yes             |
| Bluetooth          | yes             |
| LoRa Module        | SX1301          |
| LEDs               | RGB GPIO        |
| Pair Button        | GPIO            |

## Peripherals

| Name             | Value                    |
|------------------|--------------------------|
| Platform         | bobcat-g285/bobcat-g285m |
| ECC_I2C_BUS      | 2                        |
| ECC_ADDRESS      | 0x60                     |
| ECC_SLOT         | 1                        |
| LORA_RESET_GPIO  | 149                      |
| LORA_POWER_GPIO  | 125                      |
| LORA_SPI_DEV     | /dev/spidev1.0           |
| PAIR_BUTTON_GPIO | 6                        |
| HAS_RGB_LED      | true                     |
| RGB_LED_R_GPIO   | 130                      |
| RGB_LED_G_GPIO   | 128                      |
| RGB_LED_B_GPIO   | 129                      |
| EMMC_DEV         | /dev/mmcblk0             |
| SDCARD_DEV       | /dev/mmcblk1             |

## Supported Features

| Feature              | Supported | Remarks          |
|----------------------|:---------:|------------------|
| Running from eMMC    |    yes    | only bobcat-g285 |
| Running from SD card |    yes    | needs boot fixer |
| Ethernet             |    yes    |                  |
| Wi-Fi                |    yes    |                  |
| Bluetooth            |    yes    |                  |
| LoRa                 |    yes    |                  |
| ECC                  |    yes    |                  |
| LEDs                 |    yes    |                  |
| Pairing Button       |    yes    |                  |

## Installing CrankkOS

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/bobcat-g285/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/bobcat-g285/latest_beta_info.json

This device will boot CrankkOS from an SD card only after appling a boot fix. See [[Boot Fixers]] for details, choosing the `bootfixer-bobcat-g285-vXXXX.img.zip` file. Feel free to run it off the SD card or transfer it to eMMC using the following command:

    toemmc /dev/mmcblk0

If you encounter issues booting CrankkOS from the SD card or for whatever other reason you want to manually flash your eMMC, see [[Flashing Rockchip Devices]]. You will need the [`rk356x_spl_loader_ddr1056_v1.10.111.bin`](files/rk356x_spl_loader_ddr1056_v1.10.111.bin) bootloader file.

## Stuck-in-maskrom Issue

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/bobcat-g285m/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/bobcat-g285m/latest_beta_info.json

There is a known problem with this device model where some units simply won't accept the bootloader downloading command during flashing operations, therefore remaining stuck in the so-called *Maskrom* mode. The root cause is still unknown and we're not aware of a permanent fix either. However, we've got a workaround: we maintain a dedicated platform OS build called `bobcat-g285m` that boots on these devices, but only from SD card.
