# Marlin
## The [Marlin 2.0.x](https://github.com/MarlinFirmware/Marlin/tree/bugfix-2.0.x)
- In platformio.ini file, set default_envs = mks_monster8 #(or mks_monster8_usb_flash_drive, mks_monster8_usb_flash_drive_msc)
- In configuration.h file, define #define SERIAL_PORT -1 and #define MOTHERBOARD BOARD_MKS_MONSTER8
- If you not use lcd or tft, so, you can compile it, if you need lcd or other function, you can refer to Wiki other function settings.
