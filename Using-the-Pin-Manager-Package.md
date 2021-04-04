# Pin Manager Info 

The **hobby_hub_pkg** provides an API to use in your programs. 

## API

### get_gpio(tag)

Get a GPIO object for the pin. Sets up the GPIO pin and allows for setting the pin high and low.

Args:
    tag (str): tag of GPIO pin - created if not already in pin config

Returns:
    str: `Pin` object

### get_led(tag):

Get a LED object for the pin. Sets up the LED and allows for turning it on and off.

Args:
    tag (str): tag of LED pin - created if not already in pin config

Returns:
    str: `LED` object

## Example Program 

```python
from hobby_hub_pkg.pin_manager import get_led
from time import sleep

led = get_led("myled0")
delay = 1

while True:
    led.turn_on()
    sleep(delay)

    led.turn_off()
    sleep(delay)
```