## About

This page tries to explain what GPT is, what problems arise from using it and why we need to go through a complex setup before having a device properly boot (often from SD card).

## What Is GPT

GPT stands for GUID Partition Table and is the modern way of organizing partitions on a storage device (HDD, SSD, SD Card, eMMC, flash drive, etc). It is more generic and powerful than the old one (known as "DOS/MBR"), but in reality, for our use cases and devices, it brings absolutely no improvement in terms of performance and boot speed. In fact the DOS/MBR partition table format is a lot simpler, easier to understand, debug and manage.

The partition table format does not depend on the hardware; it's a choice made by the developers of the OS. At CrankkOS we prefer DOS/MBR for its simplicity, but there are devices/platforms for which we need to build CrankkOS with GPT, so that we can boot directly from SD card, utilizing their existing bootloader.

## Bootloaders

The term _bootloader_ is used here as a generic term for the program that's responsible for booting the OS. The bootloader often comes with the OS; CrankkOS always includes the bootloader in the image. For most ARM devices, this bootloader is represented by a set of _binaries_ implemented using [U-Boot](https://docs.u-boot.org/en/latest/index.html).

When you erase the eMMC and write CrankkOS on it, you basically erase the existing bootloader and OS and replace everything with CrankkOS. If done correctly, this procedure is generally expected to work without issues.

The problem appears when you want to boot CrankkOS directly from an SD card, without flashing the eMMC. If there is a valid bootloader on the eMMC, it will always be used, regardless of what's on the SD card. So the bootloader on the SD card will be disregarded. If the eMMC bootloader does not like what it sees on the SD card, it won't boot it and will proceed with the existing OS from the eMMC. This is the main reason why booting an OS from SD card is a lot more difficult than it appears to be.

So what do we do? We prepare the content of the SD card in such a way that the eMMC bootloader likes it. This generally means that we use a GPT partition table and a very specific partition layout. Rockchip devices, for example, defined their own [partition layout](https://opensource.rock-chips.com/wiki_Partitions). Where needed, we adapted CrankkOS to adhere to this partitioning structure, just so that it will boot directly from SD card. Where this was not possible, we created small OS images that we called "boot fixers", to be used one time to replace the bootloader on eMMC with our own.

## GPT Backup Issue

There's one big problem with GPT partition tables: they keep a _backup_ of the table at the end of the storage device. While there's nothing wrong with backing up this information, the end of the storage device is relative to the storage device size (i.e. the SD card size). So when you write an OS image that uses GPT, you must fix the GPT backup so that it is moved at the end of the storage device you're using. This is not something that our regular flashing tools (Balena Etcher, `dd` or similar) will do, unfortunately.

But that's just a backup, can't we use the normal GPT that's normally found at the beginning of the storage device? Well, it turns out the bootloaders that we find these days on our devices will not like it if they found a backup GPT signature at the end of the SD card but it doesn't match the one at the beginning. So the partitions on your SD card will be ignored if the GPT backup is not in place.

## Solutions

We could zero-out your storage device before flashing boot fixers or CrankkOS. This may take a lot of time and it may not be an easy task for everyone. Alternatively, one could zero out just the last 40 sectors (20480 bytes) of the SD card.

A better solution is to attempt to fix the GPT by placing a backup at the proper location, _after_ our boot fixer or CrankkOS has been written to SD card. In Linux, this can be done with `gdisk` using the `v` (verify) followed by `w` (write) commands. In Windows this could be done using `diskpart` commandline tool (untested).

## Remarks

While CrankkOS comes with a bootloader of its own (so that it can be easily flashed on an empty device), a firmware update won't update the bootloader by default. If we make a change to the bootloader, this change would need to be pushed to our devices using a dedicated post-upgrade procedure.

If you were wondering why we need to do an `ef` (erase flash) operation before flashing CrankkOS when flashing the eMMC on Rockchip devices, the reason is exactly the one described above: erasing the entire flash will ensure that no GPT backup signature will be found anymore at the end of the eMMC storage device.
