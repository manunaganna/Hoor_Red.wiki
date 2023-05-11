In order to successfully identify the different physical activities of people, we need to use the following sensors and analyze them by integrating the data detected by each sensor.

**Accelerometer:**
3-Axis Accelerometer (LSM6DSL) The LSM6DSL accelerometer can measure acceleration in three axes (X, Y, and Z). Analyzing these three-direction acceleration data could distinguish between physical activities such as walking, and running.

**Gyroscope:**
3-Axis Gyroscope (LSM6DSL) The LSM6DSL gyroscope measures angular velocity or the rate of change of an object's orientation. Combining gyroscope data with accelerometer data can enhance the accuracy of physical activity.

**Barometer:**
Barometer (LPS22HB) The LPS22HB barometer measures atmospheric pressure and temperature, which can be used to estimate altitude changes. Incorporating barometer data can help to detect activities that involve elevation changes, such as lying down, and climbing.

**Ultrasonic Ranger:**
Ultrasonic Ranger (HCSR04) The HCSR04 Ultrasonic Ranger can measure the distance between a person and the ground. Usually, we can fix the Ultrasonic Ranger in the middle of a person. By combining it with atmospheric pressure, it can enhance the accuracy of those height-change activities.