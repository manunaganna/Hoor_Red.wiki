**Network Topology and IoT Protocols:**

In this part, depending on Bluetooth components on both sides, use a point-to-point network topology to achieve wireless communication. And as for IoT protocols, Bluetooth Low Energy (BLE) will be selected.

**Data Rate:**

The data rate depends on the sampling rate of the sensors and the frequency of transmission. If the sampling rate is high, then the required data rate will be higher. Data rate = Sampling rate x Data size per sample x Number of sensors Data rate

**PC to Web Dashboard by PySerial:**

Network Topology and IoT Protocols
In this part, we use the PySerial to send the data from the PC to the "ThingSpeak" web dashboard.

**Data Rate:**

The data rate depends on the frequency of transmission (the number of sensors we used) and the size of each sensor data. Also, here is a limit when using the "ThingSpeak" web dashboard. As for the free account member, the update rate in it is 15 seconds.

**Message Protocol Diagram:**

![image](https://github.com/manunaganna/Hoor_Red/assets/110876587/ef456726-ebc2-4c2e-91a2-391b28755b67)
