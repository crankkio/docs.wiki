# Linxdot LD1000

## Specifications

| Name               | Value           |
|--------------------|-----------------|
| CPU                | BCM2835         |
| System Memory      | 2GB             |
| Onboard eMMC Flash | 32GB            |
| SD Card Slot       | yes             |
| Wi-Fi              | yes             |
| Bluetooth          | yes             |
| LoRa Module        | SX1302          |
| LEDs               | RGB LED strip   |
| Pair Button        | no              |

## Peripherals

| Name                      | Value                       |
|---------------------------|-----------------------------|
| Platform                  | raspberrypi64               |
| ECC_I2C_BUS               | 1                           |
| ECC_ADDRESS               | 0x60                        |
| ECC_SLOT                  | 1                           |
| LORA_RESET_GPIO           | 17,23                       |
| LORA_SPI_DEV              | /dev/spidev0.0              |
| HAS_LED_STRIP             | yes                         |
| EMMC_DEV                  | /dev/mmcblk1                |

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
| Pairing Button       | N/A       |         |

## Installing CrankkOS

 - Latest stable: https://crkk1.spaces.crankk.net/crankkos/raspberrypi64/latest_stable_info.json
 - Latest beta: https://crkk1.spaces.crankk.net/crankkos/raspberrypi64/latest_beta_info.json

Follow the [official Raspberry Pi CM4 flashing instructions](https://www.raspberrypi.com/documentation/computers/compute-module.html#flash-compute-module-emmc) or write the OS to an SD card.

In order for the OS to know it's running on a Linxdot LD1000 device, run the following command:

    echo linxdot-ld1000 > /data/etc/hardware_name

Reboot the device for the change to take effect.
