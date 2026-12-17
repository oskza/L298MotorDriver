# L298MotorDriver

Control a DC motor through an L298 driver on ESP32 using signed PWM values from -255 to 255.

Requires the Arduino-ESP32 2.x LEDC API.

Call `begin(pwmFrequency)` with an explicit frequency in Hz before writing outputs.
The application owns pin/channel/timer allocation; channels sharing an LEDC timer
must use compatible timing. This driver does not apply ramps, speed regulation,
motor-specific PWM limits or a wait for physical rest before direction changes.

`setOutput(0)` and `coast()` disable the bridge; `brake()` explicitly enables
active braking. `getOutput()` reports signed commanded PWM, with zero for both
coast and brake; use `getMode()` to distinguish them. Neither accessor measures
motor speed or confirms physical rest.
