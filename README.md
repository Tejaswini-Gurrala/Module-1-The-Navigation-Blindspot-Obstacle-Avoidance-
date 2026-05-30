>Module 1 - The Navigation Blindspot (Obstacle Avoidance)

>Objective :
 The objective of this module is to detect the obstacles using an Ultrasonic sensor and provide a warning through an   LED when an object is within 100 cm of the rover.

>Components Used :
 1. Arduino Uno
 2. Ultrasonic Sensor (HC-SR04)
 3. LED
 4. 220 Ω Resistor
 5. Breadboard
 6. Jumper Wires

>Code Explanation :
 The Arduino continuously measures the distance using the Ultrasonic sensor. An "if condition" checks whether the      measured distance is less than 100 cm or not. If the condition is true, the LED turns ON which indicates there is     an obstacle nearby. If the distance is more than 100 cm, the LED remains OFF.

>Code file (in C) : [Module_1_The Navigation_Blindspot.c](https://github.com/user-attachments/files/28421942/Module_1_The.Navigation_Blindspot.c)

>Mars Engineering Brief :
 Ultrasonic sensors are not reliable on Mars because the atmosphere is much thinner than Earth’s. This makes sound     waves less effective. Infrared rays also could perform poorly during dust storm because dust particles interfere      with the infrared signals. To navigate safely on Hellas Planitia, I would use radar or LiDAR sensors. Radar can work  through dust storms and LiDAR provides accurate distance measurements. Using both the sensors together would help     the rover detect obstacles and move safely.

>Tinkercad Simulation Link : https://www.tinkercad.com/things/5YxqABw7KUF-module-1/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=W6hVa6JMAMROEXonDKM2TQjKqo3hthfOXJyW8IzIi1M

