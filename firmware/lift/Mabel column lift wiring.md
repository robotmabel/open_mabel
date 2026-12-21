# Mabel column lift wiring

Raspberry Pi Pico → BTS7960 (IBT-2) driver → lift column 6-wire cable. Pin numbers are shown as GPIO · physical pin, from the firmware's config.py.

Wire colours on the right are the column cable's own colours. Thin black lines are signal jumpers (any colour). Dots are joins; the small arc is a crossing with no connection.

**Check before powering: encoder output voltage**

The encoder is powered from about 5 V (red, VSYS pin 39), but GP27 and GP28 are 3.3 V inputs and are not 5 V tolerant. Find out what kind of output the encoder has before connecting orange and white.

If it is push-pull (drives 5 V high), put a level shifter or a divider (for example 10 kΩ over 20 kΩ to GND) on each line. If it is open-collector, put its pull-ups to 3V3 (pin 36), not 5 V; the Pico's internal pull-ups will also do. A quick test: power the encoder alone, turn the column, and measure orange and white to GND with a meter.

## Pin by pin

| Pico pin | GPIO | Goes to | Wire | Job |
| --- | --- | --- | --- | --- |
| 4 | GP2 | BTS7960 RPWM | jumper | PWM, column up |
| 5 | GP3 | BTS7960 LPWM | jumper | PWM, column down |
| 6 | GP4 | BTS7960 R_EN | jumper | enable, held high |
| 7 | GP5 | BTS7960 L_EN | jumper | enable, held high |
| 31 | GP26 / ADC0 | BTS7960 R_IS, 1 kΩ to GND | jumper | motor current sense |
| 40 | VBUS | BTS7960 VCC | jumper | 5 V driver logic |
| 38 | GND | BTS7960 GND | jumper | driver logic ground |
| 39 | VSYS | column | Red | encoder power, about 4.7 V |
| 28 | GND | column | Black | encoder ground |
| 32 | GP27 | column | Orange | encoder phase A |
| 34 | GP28 | column | White | encoder phase B |
| – | – | BTS7960 M+ to column | Blue | motor + |
| – | – | BTS7960 M− to column | Brown | motor − |
| – | – | BTS7960 B+ / B− | battery leads | 24 V battery, motor power |

## Notes

- One shared ground. Pico GND, the driver's logic GND and the battery's negative must all be joined. Most IBT-2 boards tie logic GND to B− on the board; check continuity with a meter, and add a wire if yours does not.
- The column cable has its own power pins: red to VSYS (pin 39) and black to GND (pin 28), separate from the driver's VBUS (pin 40) and GND (pin 38). On USB power VSYS sits about 0.3 V below VBUS, behind the Pico's diode, which is fine for the encoder. All Pico GND pins are joined on the board, so the ground is still common.
- Driver VCC is 5 V from VBUS (pin 40), not 3V3. VBUS is only live when the Pico is powered over USB; if you later power the Pico from VSYS, move this to a 5 V rail.
- R_IS goes to GP26 with a 1 kΩ resistor from IS to GND, so current reads as a voltage on ADC0. L_IS is left unconnected.
- Direction: RPWM (GP2) drives the column up, LPWM (GP3) down. If it runs the wrong way, swap blue and brown at M+ and M−.
- Nova build: same wiring except encoder A (orange) goes to GP22, physical pin 29.