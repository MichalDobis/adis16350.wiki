#Arduino source code

##USART communication protocol
First must be send command from PC to Arduino, then can receive some data from Arduino.
<table style="width:100%">
  <tr>
    <th>Command</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>0x01,register,H-byte,LByte</td>
    <td>Writing to register. Adis has two bytes registers, so in parameter register must be High byte of address (even adress). <br><br> Example: <br> Command 0x01,0x36,0x00,0x02
change data in register SMPL_PRD (change sample rate).</td> 
  </tr>
  <tr>
    <td>0x02,register</td>
    <td>Reading from register. Arduino returns content of selected register.<br><br> Example:<br> Send 0x02,0x3C (STATUS register), then you can read 0x0001 (when everything is ok)</td> 
  </tr>
  <tr>
    <td>0x03</td>
    <td>Reading meassured IMU data. Arduino returns 12 bytes. First 6 bytes are data from gyroscope and second 6 bytes are data from accelerometer. Even bytes are high byte and odd bytes are low bytes. <br><br> Conversion example:<br> imu->angular_velocity.x = SCALE_GYRO * TWOCOMP14((((read_data[0] << 8) | read_data[1]) & 0x3FFF));</td> 
  </tr>
</table>
<br>Address of registers you can find in [datasheet](https://github.com/MichalDobis/adis16350/blob/master/ADIS16350_16355.pdf)
<br><br>Next page: [Requirements and install package](https://github.com/MichalDobis/adis16350/wiki/Requirements-and-install-package)