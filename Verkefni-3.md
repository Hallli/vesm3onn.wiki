3.1
```
1.Hver er munurinn á Arduino Uno og Raspberry Pi, nefndu helstu atrið i?:
respberry pi er tölva með stýrirkerfi og öllu meðan arduino er microconstroller sem er gerður fyrir ákveðnari verkefni

2.Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman?

þegar þú notar matrix borð þá geturu tengt arduino til að prenta á matrix og svo raspberry pi tengt i arduino til að segja hvað á að displayaa
```
3.2 

gerði upp i skola.
```
import serial
import RPi.GPIO as GPIO
import time

ser=serial.Serial("/dev/ttyACM0",9600)  #change ACM number as found from ls /dev/tty/ACM*
ser.baudrate=9600
def blink(pin):


GPIO.output(pin,GPIO.HIGH)  
time.sleep(1)  
GPIO.output(pin,GPIO.LOW)  
time.sleep(1)  
return

GPIO.setmode(GPIO.BOARD)
GPIO.setup(11, GPIO.OUT)
while True:

read_ser=ser.readline()
print(read_ser)
if(read_ser=="Hello From Arduino!"):
    while True:
        read_ser=ser.readline()
        msg = read_ser.decode('utf-8') # To convert byte strings to Unicode, líka hægt að nota bytes.decode(read_ser)
        print(msg) 
        if(msg.strip()=="Hello From Arduino!"):
        blink(11)
blink(11)
```
3.3
arduino
``` 
char receivedChar;
boolean newData = false;

void setup() {

  Serial.begin(9600);

  pinMode(3, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  
}

void loop() {

  recvInfo();
  lightLED();
  
}

void recvInfo() {

  if (Serial.available() > 0) {

    receivedChar = Serial.read();
    newData = true;
    
  }
  
}

void lightLED() {

  int led = (receivedChar - '0');

  while(newData == true) {

    digitalWrite(led, HIGH);
    delay(2000);
    digitalWrite(led, LOW);

    newData = false;
    
  }
  
}
```
```
python
import serial
ser = serial.Serial('/dev/ttyACM0',9600)
ser.write(str.encode('3'))
ser.write(str.encode('5'))
ser.write(str.encode('6'))
```
3.4
myndband 
[myndbandið](https://streamable.com/68j5hl)
```
from bluedot import BlueDot
from signal import pause

def say_hello():
    print("Hello World")

bd = BlueDot()
bd.when_pressed = say_hello

pause()
```



3.5
myndband
[myndbandið](https://streamable.com/gsuwh3)
```
from gpiozero import LED, Button

led = LED
button = Button(2)
while (condition) {
button.when_pressed = led.on
button.when_released = led.off
}
```
setja i simann
```
from bluedot import BlueDot
from signal import pause

def bd1_pressed():
print(“BlueDot 1 pressed”)

def bd2_pressed():
print(“BlueDot 2 pressed”)

bd1 = BlueDot(port = 1)
bd2 = BlueDot(port = 2)

bd1.when_pressed = bd1_pressed
bd2.when_pressed = bd2_pressed

pause()
```


3.6
```
from bluedot import BlueDot
from picamera import PiCamera
from signal import pause

bd = BlueDot()
cam = PiCamera()

def take_picture():
    cam.capture("pic.jpg")

bd.when_pressed = take_picture

pause()
```
3.7
```
from bluedot import BlueDot
bd = BlueDot()
bd.color = (0, 255, 0)
```




3.8 SPI (1%)
```
Kynntu þér Serial Peripheral Interface (SPI). Sjá t.d. Introduction to SPI Interface og SPI og svaraðu eftirfarandi spurningum:

Hvað er SPI? Hverjir eru helstu kostir og ókostir?

Serial Peripheral Interface (SPI) er tengibussi sem er almennt notaður til að senda gögn milli örstýringar og lítilla jaðartækja eins og vaktaskrár, skynjara og SD korta. Það notar aðskildar klukku- og gagnalínur ásamt völdum línu til að velja tækið sem þú vilt tala við.
Hvenær er betra að nota SPI fremur en Serial Ports (TX og RX)?

kost
Það hefur fullkominn sveigjanleika fyrir bitana sem fluttir eru þ.e.a.s ekki takmarkað við 8 bita orð.

galli
Það þarf meiri pinna á IC-pakka til að bera saman við I²C.
Það styður ekki hot swap (breytilega bæta hnúta).
Það styður aðeins eitt aðal tæki.
Hver er helsti munurinn á SPI og I2C og hvenær myndir þú frekar nota SPI?


Hvenær er betra að nota SPI fremur en Serial Ports (TX og RX)?

fyrir hraða og  það eru 4 virar og full duplex

Hver er helsti munurinn á SPI og I2C og hvenær myndir þú frekar nota SPI?
Á heildina litið er SPI betra fyrir háhraða- og lágaflsforrit, á meðan I2C hentar betur fyrir samskipti við fjölda jaðartækja, sem og í aðstæðum sem fela í sér breytilegar breytingar á aðalhlutverki tækisins á jaðartækjum í I2C strætó.
```
her er myndbandið
https://streamable.com/nuz75b
hér er koði

transmiter code:
```
//Include Libraries
#include
#include
#include

//create an RF24 object
RF24 radio(9, 8); // CE, CSN

//address through which two modules communicate.
const byte address6 = “00001”;

void setup()
{
radio.begin();

//set the address radio.openWritingPipe(address); //Set module as transmitter radio.stopListening();
}
void loop()
{
//Send message to receiver
const char text[] = “Hello World”;
radio.write(&text, sizeof(text));

delay(1000);
}

reciver code:
//Include Libraries
#include
#include
#include

//create an RF24 object
RF24 radio(9, 8); // CE, CSN

//address through which two modules communicate.
const byte address6 = “00001”;

void setup()
{
while (!Serial);
Serial.begin(9600);

radio.begin(); //set the address radio.openReadingPipe(0, address); //Set module as receiver radio.startListening();
}

void loop()
{
//Read the data if available in buffer
if (radio.available())
{
char text32 = {0};
radio.read(&text, sizeof(text));
Serial.println(text);
}
}
```