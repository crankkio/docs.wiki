# For devices that support RGB LEDs, following is a list of states and meanings of the LED colors

|  Color  |  Pattern | Meaning                                        | State Name        |
|:-------:|:--------:|------------------------------------------------|:-----------------:|
|  White  | Blinking | Device has just been powered up and is booting | powered_up        |
|  Yellow |  Steady  | Device has been connected to the local network | ip_ready          |
|  Yellow | Blinking | Device could not connect to the local network  | no_net            |
|  Green  |  Steady  | Device is ready to work as a hotspot/gateway   | lora_ready        |
|   Cyan  | Blinking | Firmware is being updated                      | updating_firmware |
| Magenta | Blinking | Device is rebooting                            | rebooting         |
|   Red   | Blinking | A general device error has been detected       | panic             |
