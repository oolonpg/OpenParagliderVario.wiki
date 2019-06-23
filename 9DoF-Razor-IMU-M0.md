https://github.com/sparkfun/9DOF_Razor_IMU

The SparkFun MPU-9250 IMU Breakout features the latest 9-axis MEMS sensor from InvenSense. Each of these 9DoF breakouts feature an MPU-9250 with a System in Package (SiP) that combines two chips: the MPU-6500, which contains a 3-axis gyroscope as well as a 3-axis accelerometer, and the AK8963, which features a 3-axis magnetometer.

[https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide](https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide)

## Hookup Guide
* Can't upload : Modify .arduino15/packages/SparkFun/hardware/samd/1.6.1/platform.txt 
`tools.bossac.path={runtime.tools.bossac-1.7.0-arduino3.path}`
### Sercom changes ... need COM for GPS
https://www.arduino.cc/en/Tutorial/SamdSercom

https://cdn.sparkfun.com/assets/learn_tutorials/5/6/7/sparkfun-9dof-razor-imu-v30-schematic.pdf

* sercom0 , PA10-PA11 , UART
* sercom1 ,  , ??
* sercom2
* sercom3 , PA22-PA23 , I2C
* sercom4 , PA12-PB10-PB11 , SPI (Legacy ICSP)
* sercom5 , PB22-PB23 , UART (EDBG)