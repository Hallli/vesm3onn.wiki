1.Hver er munurinn á Arduino Uno og Raspberry Pi, nefndu helstu atrið i?:
respberry pi er tölva með stýrirkerfi og öllu meðan arduino er microconstroller sem er gerður fyrir ákveðnari verkefni

2.Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman?

þegar þú notar matrix borð þá geturu tengt arduino til að prenta á matrix og svo raspberry pi tengt i arduino til að segja hvað á að displayaa

3.2 

gerði upp i skola.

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

covid

er með video af 3.9


3.8 SPI (1%)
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