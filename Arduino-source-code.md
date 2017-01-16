#SPI 
With Arduino SPI library is very simple set-up the SPI:

    int ss=10;
    pinMode(ss, LOW); 
    SPI.begin(); 
    SPI.beginTransaction(SPISettings(2000000, MSBFIRST, SPI_MODE3));

For writing data to Adis first bit must be 1. Next must be send lower address of register, then must be send L-byte of data. In the end are writing upper address and H-byte of data. 

    void write_register(uint8_t reg, uint8_t hi, uint8_t lo)
    {
       reg |= 0x80;
       digitalWrite(ss,LOW);
       delayMicroseconds(160);
       SPI.transfer(reg);
       delayMicroseconds(160);
       SPI.transfer(lo);
       delayMicroseconds(160);
       SPI.transfer(reg + 1);
       delayMicroseconds(160);
       SPI.transfer(hi);
       delayMicroseconds(160);
       digitalWrite(ss,HIGH);
    }

For reading data from Adis first bit must be 0. Then follow lower and upper address of registers. When you can read data you must send address of registers again. The returned value from SPI.transfer() are data.

    void read_register(uint8_t reg)
    {
      uint8_t hi = 0,lo = 0;
      digitalWrite(ss,LOW);
      delayMicroseconds(160);
      SPI.transfer(reg);
      delayMicroseconds(160);
      SPI.transfer(reg - 1);
      delayMicroseconds(160);
      hi = SPI.transfer(reg);
      delayMicroseconds(160);
      lo = SPI.transfer(reg - 1);
      delayMicroseconds(160);
      digitalWrite(ss,HIGH);
      Serial.write(hi);
      Serial.write(lo);   
    }

Complete SPI protocol for Adis you can find in [datasheet](https://github.com/MichalDobis/adis16350/blob/master/ADIS16350_16355.pdf) - page 13
#USART
USART is used for communication with PC
##Parameters
* Baudrate: 115200
* Stop bits: 1
* Parity: None
* Word = 8bit

##Communication protocol
PC must send request to Arduino, then Arduino send response to PC.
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
    <td>Reading measured IMU data. Arduino returns 12 bytes. First 6 bytes are data from gyroscope and second 6 bytes are data from accelerometer. Even bytes are high byte and odd bytes are low bytes. <br><br> Conversion example:<br> imu->angular_velocity.x = SCALE_GYRO * TWOCOMP14((((read_data[0] << 8) | read_data[1]) & 0x3FFF));</td> 
  </tr>
</table>
<br>Address of registers you can find in [datasheet](https://github.com/MichalDobis/adis16350/blob/master/ADIS16350_16355.pdf)
<br><br>Next page: [Requirements and install package](https://github.com/MichalDobis/adis16350/wiki/Requirements-and-install-package)