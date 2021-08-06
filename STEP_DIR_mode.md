# Drivers
- Support all driver modules from MKS, for example: MKS TMC2209,MKS TMC2226,MKS TMC2208,MKS TMC2225,MKS A4988
- Support driver modules from other manufacturers

# Board microstep jumpers set
- According to the subdivision table of the driver, set the jumper connection of M0, M1, M2 of the motherboard
- MKS TMC2209/TMC2226(GND=jumper disconnect, VCC=jumper connect)
  - M0=GND,M1=GND, 8 microstep
  - M0=VCC,M1=GND, 32 microstep
  - M0=GND,M1=VCC, 64 microstep
  - M0=VCC,M1=VCC, 16 microstep

- MKS TMC2208(GND=jumper disconnect, VCC=jumper connect)
  - M0=GND,M1=GND, 8 microstep
  - M0=VCC,M1=GND, 2 microstep
  - M0=GND,M1=VCC, 4 microstep
  - M0=VCC,M1=VCC, 16 microstep

- MKS TMC2225(GND=jumper disconnect, VCC=jumper connect)
  - M0=GND,M1=GND, 4 microstep
  - M0=VCC,M1=GND, 8 microstep
  - M0=GND,M1=VCC, 16 microstep
  - M0=VCC,M1=VCC, 32 microstep