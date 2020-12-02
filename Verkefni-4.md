vann með stebba

4.1
https://www.youtube.com/watch?v=UXrQrbj1CFs
```
"""
'digital_in.py'
==================================
Example of sending button values
to an Adafruit IO feed.
 
Author(s): Brent Rubell, Todd Treece
"""
# Import standard python modules
import time
 
# import GPIO
import RPi.GPIO as GPIO
 
# import Adafruit IO REST client.
from Adafruit_IO import *

# Set to your Adafruit IO key.
# Remember, your key is a secret,
# so make sure not to publish it when you publish this code!
ADAFRUIT_IO_KEY = 'aio_wcDP36Crodlsg0Zd8uUd8MMh5KcR'
 
# Set to your Adafruit IO username.
# (go to https://accounts.adafruit.com to find your username)
ADAFRUIT_IO_USERNAME = 'Stebbio3'
 
# Create an instance of the REST client.
aio = Client(ADAFRUIT_IO_USERNAME, ADAFRUIT_IO_KEY)
 
try: # if we have a 'digital' feed
    digital = aio.feeds('digital')
except RequestError: # create a digital feed
    feed = Feed(name="digital")
    digital = aio.create_feed(feed)
 
# button set up
GPIO.setmode(GPIO.BCM)
GPIO.setup(21, GPIO.IN, pull_up_down=GPIO.PUD_UP)
button_current = 0
 
try:
    while True:
        if GPIO.input(21):
            button_current = 0
        else:
            button_current = 1
        print('Button -> ', button_current)
        aio.send(digital.key, button_current)
        time.sleep(1)
finally:
    GPIO.cleanup()
```
Verkefni 4.2

https://www.youtube.com/watch?v=GPpklfnjneY

```
import RPi.GPIO as GPIO

from time import sleep

GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD, initial=GPIO.LOW)
GPIO.setup(10, GPIO.OUT, initial=GPIO.LOW)
GPIO.setup(5, GPIO.OUT, initial=GPIO.LOW)
GPIO.setup(7, GPIO.OUT, initial=GPIO.LOW)

while True:
    sleep(3)
    GPIO.output(5, GPIO.HIGH)
    sleep(1)
    GPIO.output(5, GPIO.LOW)
    sleep(1)
    GPIO.output(10, GPIO.HIGH)
    sleep(1)
    GPIO.output(10, GPIO.LOW)
    sleep(1)
    GPIO.output(7, GPIO.HIGH)
    sleep(1)
    GPIO.output(7, GPIO.LOW)
    sleep(1)
    GPIO.output(5, GPIO.HIGH)
    sleep(0.5)
    GPIO.output(10, GPIO.HIGH)
    sleep(0.5)
    GPIO.output(7, GPIO.LOW)
    sleep(5)
    GPIO.output(5, GPIO.HIGH)
    sleep(0.5)
    GPIO.output(10, GPIO.HIGH)
    sleep(0.5)
    GPIO.output(7, GPIO.HIGH)
    sleep(3)
    for x in range(10):
        GPIO.output(5, GPIO.HIGH)
	sleep(0.1)
        GPIO.output(10, GPIO.HIGH)
	sleep(0.1)
        GPIO.output(7, GPIO.HIGH)
	sleep(0.1)
        GPIO.output(5, GPIO.LOW)
	sleep(0.1)
        GPIO.output(10, GPIO.LOW)
	sleep(0.1)
        GPIO.output(7, GPIO.LOW)
	sleep(0.1)
```

Verkefni 4.3

https://www.youtube.com/watch?v=ZjUDhYmXdHY

```
import RPi.GPIO as GPIO
from Adafruit_IO import Client, Feed, Read
import time
import digitalio
import board

ADAFRUIT_IO_KEY = "aio_lTvE319GEUzjHYzXIuUd8MMh5KcR"

ADAFRUIT_IO_USERNAME = 'Stebbio3'

aio = Client(ADAFRUIT_IO_USERNAME, ADAFRUIT_IO_KEY)

try:
    type = aio.feeds('type')
except RequestError:
    feed = Feed(name='type')
    type = aio.create_feed(feed)

takki = digitalio.DigitalInOut(board, D12)
takki.direction = digitalio.Direction.INPUT
takki.pull = digitalio.Pull.UP


while True:
    if not takki, value:
	aio.send(type.key, skilabod)
    else:
	aio.send(type.key, 5)

    time.sleep(1)
```


Verkefni 4.4
https://www.youtube.com/watch?v=e0aEfs2njPw
```
'digital_out.py'
===================================
Example of turning on and off a LED
from the Adafruit IO Python Client

Author(s): Brent Rubell, Todd Treece
"""
import time

# import GPIO
import RPi.GPIO as GPIO

# import Adafruit IO REST client.
from Adafruit_IO import *

# Set to your Adafruit IO key.
# Remember, your key is a secret,
# so make sure not to publish it when you publish this code!
ADAFRUIT_IO_KEY = 'aio_wcDP36Crodlsg0Zd8uUd8MMh5KcR'

# Set to your Adafruit IO username.
# (go to https://accounts.adafruit.com to find your username)
ADAFRUIT_IO_USERNAME = 'Stebbio3'

# Create an instance of the REST client.
aio = Client(ADAFRUIT_IO_USERNAME, ADAFRUIT_IO_KEY)

# led set up
led_pin = 19

GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)
GPIO.setup(led_pin, GPIO.OUT)
pwm = GPIO.PWM(led_pin, 100)
pwm.start(0)
prev_read = 0

try:
    analog = aio.feeds('analog')
except RequestError:
    feed = Feed(name='analog')
    analog = aio.create_feed(feed)
 
def mapper(x, in_min, in_max, out_min, out_max):
    return int((x-in_min) * (out_max-out_min) / (in_max-in_min) + out_min)

while True:
    analog_read = aio.receive(analog.key)
    if analog_read.value != prev_read:
        print('received <- ', analog_read.value)
        analog_value = mapper(int(analog_read.value),0,1020,0,100)
        pwm.ChangeDutyCycle(analog_value)
    prev_read = analog_read.value
    time.sleep(0.75)

```
Verkefni 4.5
https://streamable.com/u0t8vz
```
import time

import serial

from Adafruit_IO import Client, Feed, RequestError

ADAFRUIT_IO_KEY = 'aio_wcDP36Crodlsg0Zd8uUd8MMh5KcR'
ADAFRUIT_IO_USERNAME = 'Hallli'
aio = Client(ADAFRUIT_IO_USERNAME, ADAFRUIT_IO_KEY)

try:
    analog = aio.feeds('analog')
except RequestError: 
    feed = Feed(name='analog')
    analog = aio.create_feed(feed)

ser = serial.Serial('/dev/ttyACM0', 9600)

while True:
    readvalue = ser.readline()
    value = readvalue.decode('utf-8')
    print("Analog data ->",value)
    aio.send(analog.key, value)
    time.sleep(0.75)
```