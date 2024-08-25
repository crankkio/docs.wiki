## About

Many devices come with stock OSes that prevent booting from SD card or replacing the OS itself with a custom one. While there usually are methods flash a custom OS, these often involve physical intervention, opening the device case or even customized hardware.

In an effort to make life easier for our users, we built a set of dedicated _helper_ OSes that, once flashed and booted from an SD card, will "fix" the boot process, allowing CrankkOS to boot from SD card. We call them _boot fixers_.

Unfortunately each manufacturer and device model comes with its own specific OS and therefore we need to maintain separate boot fixer OSes for the various platforms. To make matters even worse, different software versions of the same platform may require different boot fixer OS variants.

## Procedure

1. Download the boot fixer OS variant(s) for your platform. See below for [download links](#download-links).
2. Extract the downloaded OS image.
3. Write the extracted OS image to the SD card using a tool such as [Rufus](https://rufus.ie/en/). It is important to use a tool that adjusts the GPT partition table after flashing the image, according to the SD card size. On Linux, writing the image with `dd`, followed by `gdisk` with `v`, `w` and `q` commands will do.
4. Insert the SD card into your device and power it by plugging in the power connector.
5. Wait for 1 minute; if it works, it's done in at most 30 seconds. On some platforms, you'll see the LED(s) blinking when it's done.
6. Unplug the power connector and eject the SD card.
7. Flash the CrankkOS image for your platform on the SD card.
8. Insert the SD card into your device again and power it by plugging in the power connector. Your device should now run CrankkOS.
9. Optionally, transfer CrankkOS to eMMC (where available), using e.g.:

       toemmc /dev/mmcblk0  # Adjust this to your eMMC block device!

   Then reboot.

## Download Links

You can inspect the list of all fixers with available variants (latest versions) here: https://crkk1.spaces.crankk.net/boot-fixers/latest.txt.

To download your file, build the URL by replacing `latest.txt` with your desired file from the list.

## Notes & Troubleshooting

**Warning**: If a boot fixer succeeds, it will prevent the original OS from booting. There's no (easy) way to go back.

If a boot fixer fails, it won't break or harm your device in any way. You can try as many fixer variants as you want until one succeeds.

We tried to make it easy for you to know when a fixer succeeds by making the LED(s) blink indefinitely at the end of the process. Unfortunately, on some platforms, this doesn't work and you'll have to try it by attempting to boot CrankkOS.

These fixers only work if the device runs its original, stock OS.

Keep running CrankkOS from SD card or transfer to eMMC? Once you have "fixed" your boot loader, your original OS won't boot anymore so there's no point in keeping it. eMMC is usually faster and more reliable than an SD card, so ideally you should transfer to eMMC and ditch the SD card.