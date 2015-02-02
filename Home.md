## Welcome to the UberLRS-firmware wiki!

## Feature wish list

### TX
* 0-255 over the air channels
* adjustable resolution channels (1-16 bit, with/without compression)
* adjustable update rate per channel (or channel group)
* model match
* PPM 'back'link (force feedback)
* inputs: PPM (upto 2 streams), PXX, joystick, wiimote, DSMx, SBUS, spek
* telemetry: frsky D/X, mavlink, transparent, force feedback, etc
* models: external/relay, JR, mini
* buzzer? speech?
* tons of LEDs
* poor antenna / no antenna / SWR meter / antenna analyzer

### RX
* wireless firmware updates
* innovative beacon
* every type of rssi/lq
* outputs: ppm2x/sbus/spek/sumd
* Flexible failsafe configuration (staged, PPMstop, PWM stop selectable per channel)
* Diversity on RX, SBUS slave input.
* models: mini (PPM only), micro (4-6 channel), mega(8-12 channel), massive(16+ch)
* adjustable 'update' rate on outputs (50-400z) can be set for subgroups allowing e.g. 4 outputs at 400Hz + 4 at 50Hz etc.
* tons of LEDs
* 'ratelimit' for channels (servo slowdown for retracts etc.)

### RF
* unique bind code (use serial from TX CPU)
* smart hop resync
* presets for range vs. refresh
* telemetry
* cca
* dynamic link testing/rxbw
* spectrum analyzer, tx and rx-wireless
* dynamic power control (when telemetry used)

### Other
* openTX integration
* 'upgrade' support, old settings imported on FW upgrade
* realtime OS, like CoOS. This may make the code quite a bit more maintainable. 

### Auxilary features
* beacon mode that's super interesting and innovative
* coords on beacon (steal from telemetry stream)
* FSK modem on RX (using DAC)

### HW ideas
* CPU STM32F30x
* RF CC112x
* PA/LNA ?
* power management