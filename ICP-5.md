# Introduction
With ICP 5, we had to make use of the ultrasonic sensor. The Arduino would receive information from the ultrasonic sensor module and send it to a LCD or serial monitor. With that done, we had to save the data that the Arduino sent.

# Requirements
* Arduino
* Ultrasonic Sensor Module
* Connecting Wires
* LCD screen

# Process
I set up the Arduino and Ultrasonic Sensor as per the circuit diagram. Following that I entered the code provided for the ICP in the Arduino IDE and uploaded it to the Arduino. I also opened up the Serial Monitor available in the IDE itself. As I opened it, I could see the distance being shown repeatedly. Then, moved the sensor around and placed in front of various objects. The distance being broadcasted in the Monitor changed depending on the distance the object was placed at. The following is the setup for the ICP.
![](https://i.imgur.com/HAHgCbY.png)

## Source Code
![](https://i.imgur.com/kuuUNGr.png)
![](https://i.imgur.com/zHGTxJr.png)

Second, we had save the distance log that was being printed on the monitor as a text based file. For this, I downloaded an external program called HyperTerminal. With the help of HyperTerminal I was able to save the .txt file for the duration of ultrasonic sensor being active.

# Conclusion
With this ICP we were able to get familiar with ultrasonic Sensors. Ultrasonic sensor have real life application to help detect distance, most famously used in self driving car or even collision detection on other cars.

# Video Link
https://youtu.be/CuADLW46eDI