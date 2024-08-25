### Flash Erasing

Make sure you **erase the flash** before flashing CrankkOS. The reason behind this step is that GPT saves a backup at the end of the block device (last 30-something sectors) and the bootloader may get confused by it. Erasing the flash will ensure there's no GPT (neither main, nor backup) at all on the eMMC and the only thing present will be CrankkOS.

### Clearing SD Cards

Whether you want to use a [[boot fixer|Boot-Fixers]] or you wish to run CrankkOS directly from an SD card, it is a good idea to erase it completely. This means writing zeroes all over its storage space, before writing the actual OS onto it. See the explanation above for the reason behind this.