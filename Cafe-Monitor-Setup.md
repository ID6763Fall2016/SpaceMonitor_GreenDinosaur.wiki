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


####Assembly
1. Laser cut the pieces of the house template on 1/16" chipboard.
2. Use hot glue to put together the four side walls.
  * the two pentagons and the two rectangle pieces
3. Glue the bottom piece to the four walls.
  * the bottom piece is the square with four outward extensions
4. Glue a piece of tracing paper over the windows inside the house.
5. Tape the microphone to the underside of the roof piece so that it can be seen through the hole from the outside.
  * the roof pieces are the rounded rectangles with holes in the middle
6. Like in the previous step, the photoresistor should be taped to the underside of the second roof piece.
7. Secure the temperature and humidity sensor in the rectangular hole in the side wall.
8. Wire the breadboard with the button, resistor, and additional external wires through the hole in the side wall so that they are outside the house.
9. Place the raspberry pi inside the house.
10. Finally, place the two roof pieces on top of the house.

##How to Use the Code: