****Progress as of 11-05-2023****

**Sensor Data Initialization:**

All sensors we need in this project can get real-time data.

**Web Dashboard Platform Setup:**

Accelerometer: https://thingspeak.com/channels/2143468/private_show

Gyroscope: https://thingspeak.com/channels/2143469/private_show

Barometer and Ultrasonic Ranger: https://thingspeak.com/channels/2143471/private_show

** nRF52840 **
Mobile Node:
Successfully executes BLE advertising such that it re-advertises when node disconnects to base.

Base Node (nRF52480 Dongle):
Successfully BLE passive scan for connectable devices and matches UUID with that of Mobile node and re-initiates BLE passive scan once connection is dropped.





