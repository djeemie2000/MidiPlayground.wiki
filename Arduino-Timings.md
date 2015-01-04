### Arduino Uno timings

* AnalogRead x 10000 = 1120 msec => 1.1 mSec
* DigitalRead x 10000 = 50 msec => 5 uSec
* DigitalWrite x 10000 = 53 msec => 5 uSec
* Serial.print(int) x 100 = 12 mSec @115200 Baud => 0.12 mSec
* Serial.print(int) x 100 = 163 mSec @9600 Baud => 1.63 mSec