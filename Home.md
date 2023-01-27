# abrIoT DHT11 RS-485 modbus capable Temperature & Humidity Sensor

## Installing the firmware
1. Connect the Sensor to your computer
2. Open Arduino IDE
3. Set the required modbus address (default is 2)
4. Upload the firmware
5. Mount the Sensor (if necessary)
6. Connect the Sensor to RS-485 network and to the power supply
7. Test the Sensor: try to read the holding registers and confirm the proper operation

## Modbus registers
The Sensor has 2 default registers:
* Register 1 - Temperature (unsigned integer)
* Register 2 - Humidity (unsigned integer)

## Conversion of the values
Please note that the modbus values are stored as integers. To achieve this, Float values are multiplied by 100 and converted to integer.
Therefore, you will want to divide the readings by 100 to get the proper results.

JavaScript (Node-RED) example for the conversion:
`let temperature = msg.payload / 100;
msg.payload = temperature;
return msg;`




