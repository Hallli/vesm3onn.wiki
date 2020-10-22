1. Blikkandi ljós og GPIO (3%)
Láttu LED blikka á brauðbretti með python kóða. Notaðu RPi.GPIO með BCM númerakerfinu. Sjá t.d. blink tutorial (notar BOARD)

```
import RPi.GPIO as GPIO # Import Raspberry Pi GPIO library
from time import sleep # Import the sleep function from the time module
GPIO.setwarnings(False) # Ignore warning for now
GPIO.setmode(GPIO.BOARD) # Use physical pin numbering
GPIO.setup(8, GPIO.OUT, initial=GPIO.LOW) # Set pin 8 to be an output pin and set initial value to low (off)
while True: # Run forever
GPIO.output(8, GPIO.HIGH) # Turn on
sleep(1) # Sleep for 1 second
GPIO.output(8, GPIO.LOW) # Turn off
sleep(1) # Sleep for 1 second
```
tók ekki myndband af ljósinu
en gerði það

2. PIR hreyfiskynjarinn (4%)
Notaðu PIR hreyfisyknjara til að kveikja á LED.
```
python -c “import picamera”
python3 -c “import picamera”

from time import sleep
from picamera import PiCamera
camera = PiCamera()
camera.resolution = (1024, 768)
camera.start_preview()

#camera warm-up time
sleep(2)
camera.capture( ‘image.jpg’ )
```
![mynd](https://maker.pro/storage/QhzKzlR/QhzKzlRqaYmo7rKdyYdXGT6MhAoyt7FNhIHeathk.png)

covid -