# Config
- If use the board's TF card, you need set it
  - In platformio.ini file
    - Set default_envs = mks_robin_nano_v3 //Cann't set it to mks_robin_nano_v3_usb_flash_drive or mks_robin_nano_v3_usb_flash_drive_msc
  - In Configuration.h file
    - Enable: #define SDSUPPORT

- If use LCD's SD card, you also need set it
  - In pins_MKS_MONSTER8.h file
    - Set: #define SDCARD_CONNECTION LCD