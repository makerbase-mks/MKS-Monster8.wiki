# Config
- In platformio.ini file
  - Set: default_envs = mks_robin_nano_v3_usb_flash_drive // or = mks_robin_nano_v3_usb_flash_drive_msc

- In Configuration.f file
  - Enable: #define SDSUPPORT

- In Configuration_adv.h file
  - Enable: #define USB_FLASH_DRIVE_SUPPORT

# Tips
- **TF card and Udisk cannot be used at the same time**
