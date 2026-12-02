# COGO · Wearable Safety Prototype for Construction Workers

Our student team built a watch and helmet for the NYU Tandon IESOSC mini hackathon and won first place. I wrote the Arduino C++ firmware and helped assemble the 3D-printed parts. We also interviewed a construction manager about how someone might use the devices on a job.

## What the prototype does

On the [watch](COGO.ino), one button switches between an ultrasonic distance reading and a set of timed screens on a 128 × 64 OLED. Averaging ten light readings and using separate on and off thresholds helps keep the work light from flickering. On the sensor screen, a high raw sound reading lights an LED and displays an ear-protection prompt.

The [helmet](HELMET_COGO.ino) reads three force sensors and sounds a local buzzer when a reading crosses a threshold. The watch’s pulse graph is simulated. We did not calibrate the force or sound readings for injury detection or occupational noise measurement.

## Inspect or run a sketch

The watch and helmet are separate Arduino programs. Copy each sketch into its own folder of the same name before opening it in the Arduino IDE. The watch uses Wire, Adafruit SSD1306, Adafruit GFX, and TimeLib. Check the pin definitions at the top of each sketch against your board before uploading.

| Watch input or output | Connection |
| --- | --- |
| OLED display | I²C, address 0x3C |
| Light and sound sensors | A0 and A1 |
| Mode button and ultrasonic sensor | D2 and D7 |
| Work light and sound alert | D9 and D10 |
| Distance-mode indicator output | D13 |

The [accelerometer](AxisAccelerometer.ino) and [Bluetooth](BluetoothModuleCOGO.ino) sketches are separate module experiments. The helmet demo gives feedback locally.

## What I would change

Distance mode returns before the watch updates its light and sound logic. In the next version I would separate sensor sampling from the display mode, then test whether pressing the button changes only what someone sees. The assembled prototype also made clear how much space the wiring takes inside a wearable enclosure.
