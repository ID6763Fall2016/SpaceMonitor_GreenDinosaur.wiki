# Files
Main code: Space_Monitor/sm.js

HTML/CSS folder: Space_Monitor/sm/

Database folder: Space_Monitor/db/

run with "node sm.js"

# Sensor Connections

| Sensor Pins  | Raspberry Pi 3 Pins | ADS1115 Pins | FTDI Pins |
| ------------- | ------------- | -------------| -------------|
| Button Pin 1  | 3.3 V or GPIO 27 |||
| Button Pin 2  | GND (through 10K resistor) |||
| Button Pin 3 | GPIO 17  |||
| LED +    |  GPIO 18 |||
| LED -    | GND |||
| DHT22 VDD  | 3.3 V |||
| DHT22 GND  | GND |||
| DHT22 Data | GPIO 4 |||
| Photoresistor Pin 1 | GND |||
| Photoresistor Pin 2 | 3.3 V (through 10K resistor) |A3||
|SPW2430 Vin |3.3 V|| |
|SPW2430 GND| GND|||
|SPW2430 DC ||A0| |
||3.3 V|VDD||
||VDD|GND||
||SCL|SCL||
||SDA|SDA||
||UART0 RX||TX|
||UART0 TX||RX|
||GND||GND|
