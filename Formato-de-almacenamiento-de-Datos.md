# Sistema de adquisicion de datos en Arduino

## Librerias usadas
* Adafruit_Sensor
* DHT-sensor-library
* DS1302
* LiquidCrystal_I2C
* Time
* SPI
* SD

## Formato de guardado

En la SD vamos a guardar un fichero de texto **datos.txt** en formato CSV. Cada lectura tendrá el formato siguiente:
* (timestamp) -> YYYY-MM-DD hh:mm:ss
* (humedad) -> xx.xx
* (temperatura Celsius) -> xx.xx
* (sensacion termica) -> xx.xx
* (NO2) -> xxxx
* (CO) -> xxxx
* MQ-St -> xxxx
