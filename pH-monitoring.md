To keep it accessible to everyone, we use a 5V pH sensor for Arduino. This come with a problem, this sensor uses 5V analog signal and [[Raspberry|Controller Hardware]] uses only digital 3,3V. 
To solve it, we add to the circuit an Level shifter (voltage converter for logic values). We also have to solve the lack of analog input on the raspberry, so we use the ADS1115 or ADS1015 analog to digital converter. This can communicate with the raspberry using the I2C protocol.

The sequence of steps are:
```
             i2c                     i2c      voltage
Raspberry Pi <-> Logic level shifter <-> ADS1x15 <- pH Sensor
    3,3V             3,3V <-> 5V           5V
```    


![pH configuration](https://github.com/VitorFrost/photobioreactor/blob/main/Images/ph_sensor.jpg)