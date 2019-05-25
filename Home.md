# LED light controlling
## Colors
`echo "red" > /sys/class/leds/a3g_led/color`

`echo "yellow" > /sys/class/leds/a3g_led/color`

`echo "blue" > /sys/class/leds/a3g_led/color`

`echo "green" > /sys/class/leds/a3g_led/color`

`echo "white" > /sys/class/leds/a3g_led/color`

`echo "off" > /sys/class/leds/a3g_led/color`

## Blinking
`echo "yes" > /sys/class/leds/a3g_led/blink`

`echo "no" > /sys/class/leds/a3g_led/blink`

## Brightness
`cat /sys/class/leds/a3g_led/max_brightness`