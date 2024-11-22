These are the steps that will guide you through obtaining SSH root access on ClodPi Pro Indoor devices.

1. Open the case of your device. You'll need access to the 4-pin header labeled `J7`.
2. Use a USB-to-serial adapter (3.3V) to connect your PC to the device board. Connect its 3 terminals as follows:
    - `GND`: pin closest to the `J7` label
    - `RX`: pin next to `GND`
    - `TX`: pin next to `RX`
3. Use a serial terminal program that allows using a baud rate of `1500000`.
4. Boot your device; you should see the boot log showing up on the terminal. If that's not the case, try swapping `RX` with `TX`.
5. Reset your board (either using the small button on the back or by unplugging/plugging back the power connector). Be prepared to hit Ctrl+C multiple times right away, until the boot log stops, saying:

       => <INTERRUPT>

   If the boot process doesn't stop with the above line, try again a few times. If you still can't get it to stop, ensure that both `RX` and `TX` serial wires are properly connected.
6. Enter the following command, which will temporarily override the OS init command to do our required changes:

       setenv bootargs init=/bin/bash -c '"mount -o remount,rw / && usermod --password \\$1\\$cbpX1g7N\\$y80fmMdzlsjFZtjdINW1b1 clodpi && sed -i s/\\#PermitRootLogin/PermitRootLogin/ /etc/ssh/sshd_config && echo Happy Crankking && sleep 10000"'

7. Enter the following command, which will boot the OS:

       run bootcmd

   If everything goes well, you should see the boot log ending with a welcoming message. You can reset your device now and enjoy Crankking! Use the following credentials to log in remotely via SSH:

      - username: `clodpi`
      - password: `B@tch0n3`

   You can use `sudo -i` to gain root access. Use the `docker` command as usual to run your docker containers.
