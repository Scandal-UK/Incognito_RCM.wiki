A NAND backup actually consists of three backups; **BOOT0**, **BOOT1** and **RAWNAND.BIN**.

> You should create a new backup **each time** that you update the official firmware on your SysNAND! It will save you a lot of trouble if you need to use it.

- Download latest Hekate
- Extract "bootloader" folder to SD card
- Inject Hekate bin payload

**Backup SysNAND:**
- In Hekate, select `Tools`
- Tap on `Backup eMMC`
- Select `eMMC BOOT0 & BOOT1` (always backup this)
- Wait for it to complete and tap `Close`
- Select `eMMC RAW GPP`
- Wait for it to complete and tap `Close`

Finally - copy the files from the SD card to somewhere SAFE (preferably in more than one place).