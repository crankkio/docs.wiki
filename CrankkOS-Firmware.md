## About

CrankkOS firmware comes as a compressed image file of a Linux-based operating system. It is designed to be minimal, dedicated to hotspots and as resilient as possible.

The various hardware platforms the [[supported devices]] are based on have different builds (and versions) of CrankkOS.

Source code lives [here](https://github.com/crankkio/crankk-os) and is based on [thingOS](https://github.com/ccrisan/thingos/wiki), which in turn is based on [BuildRoot](https://buildroot.org/). Most of the configuration details that are documented in thingOS's wiki apply to CrankkOS as well.

## Latest Version

Latest versions for each available platform is always available at the following URLs:

    https://crkk1.spaces.crankk.net/crankkos/<platform>/latest_beta_info.json
    https://crkk1.spaces.crankk.net/crankkos/<platform>/latest_stable_info.json

For example, at the time of writing, https://crkk1.spaces.crankk.net/crankkos/bobcat-g280/latest_beta_info.json has the following JSON content:

    {
        "path": "/crankkos/bobcat-g280/crankkos-bobcat-g280-1.1.0-beta.5.img.xz",
        "version": "1.1.0-beta.5",
        "date": "2024-08-19"
    }

So the full URL to the OS image to be downloaded, corresponding to the details above, is:

    https://crkk1.spaces.crankk.net/crankkos/bobcat-g280/crankkos-bobcat-g280-1.1.0-beta.5.img.xz

## Automatic Firmware Updates

By default, devices are configured to automatically look for the latest stable firmware version for their platform, once per day. If a different version (from the currently installed one) is detected, it will be downloaded and applied. This mechanism allows upgrades as well as downgrades.

To disable (or enable back) automatic firmware updates on a device, use the following command:

    fwupdate auto off  # or on

To enable (or disable) beta (prereleases) channel, use the following command:

    fwupdate prereleases on  # or off

To display the current version, run:

    fwupdate current

To display the latest version (including download details), run:

    fwupdate latest

To install a specific firmware, assuming you know its URL, use the following command:

    fwupdate install <url>
