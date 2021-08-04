# Libraries
For this project I needed to use two primary Arduino libraries, one to read the SDI-12 data and the other to transmit the data via LoRa to the reciever.

## SDI-12 (SDI12.h)
The best (maybe the only) Arduino library for SDI-12 sensors was created and is maintained by EnviroDIY ([located here](https://github.com/EnviroDIY/Arduino-SDI-12)). One common issue with this library though is that it interferes with any other library that uses interrupts, something that many different libraries use (including some LoRa libraries). This made the project a lot trickier and forced me to pair down the shields I have hoped to connect to simply the LoRa shield. Importantly though! EnviroDIY has created their own Arduino type controller called the [Mayfly](https://www.envirodiy.org/mayfly/) that can help you get around these issues and incorporate more components (it's also just a great little board). 

## LoRa (LoRa.h)
While there are several LoRa libraries out there, some that are simple and some that are complex and incorporate LoRaWAN, the one that I chose for this project was the [LoRa.h library](https://github.com/sandeepmistry/arduino-LoRa). One of the key reasons I selected this library (and not the RadioHead one), is because it doesn't have as many interrupt issues (you can turn on and off the interrupts), resulting in far fewer code lockups when combined with the SDI-12 library. Additionally, LoRa.h allows you to send a string as a LoRa message (the string doesn't need to be converted in a char array first) which makes the code even simpler and saves you a step or two. One thing about this library though is that it is very basic. There is no addressing, no encryption built in, you are only sending raw radio packets out, which may or may not work for your specific design.

# Node
The node is the fundamental component of the LoRa telemetry system. Nodes collect data and send it over LoRa to gateways (they can also receive data from gateways in more complex LoRa designs).

The code I developed for this project is as follows:

`
#include <SPI.h> // Necessary for SPI communication to the LoRa radio
#include <LoRa.h> // LoRa library
#include <SDI12.h> // SDI-12 sensor reading library

#define DATA 4 // The SDI-12 bus pin number (this may vary based on the board you are using, but on an Uno it can be any pin, except those used by the LoRa radio)

String myCommand = ""; // Setup the SDI-12 command string
String sdiResponse = ""; // Allocate space for the SDI-12 sensor output

const long frequency = 915E6; // LoRa frequency (this is specific to your region of the world and radio, check the LoRaAlliance website)

const int csPin = 10; // LoRa radio chip select (specific to radio, for the Dragino v1.4 shield the pin is 10)
const int resetPin = 9; // LoRa radio reset pin
const int irqPin = 2; // Hardware interrupt pin, only necessary for receiving LoRa packets, must match your board

unsigned long awake_interval = 300000; // Take a measurement and send a radio packet every 5 minutes (make sure to obey LoRa radio use limits)
unsigned long previousMillis = 0; // Set up the previousMillis value

SDI12 mySDI12(DATA); // Define the SDI-12 bus pin as an SDI-12 bus pin

void setup() {

`