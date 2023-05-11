In order to judge the success of a well-designed system, we determine whether the design of the system meets the requirements based on the following movement characteristics: 

**Running Motion Recognition:**

Running is a strenuous motion. During running, there is a more noticeable change in speed and direction. Therefore, in order to be able to correctly identify running and other physical activities, it is possible to focus on the data concerning acceleration and gyroscope.

**Walking Motion Recognition:**

Walking is a moderate motion. In the process of walking, speed, and direction will also change, but the speed change is much lower compared to running. Therefore, in order to correctly identify walking, the same need to focus on the data about acceleration and gyroscope. (The acceleration value will be smaller than the acceleration during running)

**Climbing Motion Recognition:**

For Climbing, since there is a clear difference between the change in height and other physical activities, in order to identify the behavior of Climbing, focus on atmospheric pressure and distance measured by Ultrasonic Ranger. Also about Acceleration and gyroscope data should also not be neglected

**Lying Motion Recognition:**

Lying can be seen as a static motion. In this motion, its horizontal acceleration and angular velocity are minimal. And the distance measured by Ultrasonic Ranger should also be approximately 0. Therefore, based on these three characteristic data, it should be possible to distinguish lying from other physical activities

**Standing Motion Recognition:**

Standing is also a static motion. In this motion, the acceleration and angular velocity are also minimal. However, the distance measured by Ultrasonic Ranger is obviously different from that of Lying. Therefore, based on these three characteristics, it should be possible to identify the activity of Standing.



Further the KPIs have been extended to measure the success of the project:
* Robust Model trained on sufficiently large dataset (i.e. 17,000 datapoints per motion).
* Minimum of 85% accuracy acquired in detecting the motions described above.
* Variability of user does not effect the performance of the model.
* Robust overall system that does not break under user stress (i.e. Re-connectivity, buffered sampling rate)
* The web dashboard can successfully display the training data and ~2s real-time activity sensor data.








