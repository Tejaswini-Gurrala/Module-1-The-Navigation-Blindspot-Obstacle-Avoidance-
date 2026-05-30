>Module 1 - The Navigation Blindspot (Obstacle Avoidance)

>Objective :
 The objective of this module is to detect the obstacles using an Ultrasonic sensor and provide a warning through an   LED when an object is within 100 cm of the rover.

>Components Used :
 1. Arduino Uno
 2. Ultrasonic Sensor (HC-SR04)
 3. LED
 4. 220 Ohm Resistor
 5. Breadboard
 6. Jumper Wires

>Code Explanation :
 The Arduino continuously measures the distance using the Ultrasonic sensor. An "if condition" checks whether the      measured distance is less than 100 cm or not. If the condition is true, the LED turns ON which indicates there is     an obstacle nearby. If the distance is more than 100 cm, the LED remains OFF.

>Code file (in C) : [Module_1_The Navigation_Blindspot.c](https://github.com/user-attachments/files/28421942/Module_1_The.Navigation_Blindspot.c)

>Mars Engineering Brief :
 Ultrasonic sensors are not reliable on Mars because the atmosphere is much thinner than Earth’s. This makes sound     waves less effective. Infrared rays also could perform poorly during dust storm because dust particles interfere      with the infrared signals. To navigate safely on Hellas Planitia, I would use radar or LiDAR sensors. Radar can work  through dust storms and LiDAR provides accurate distance measurements. Using both the sensors together would help     the rover detect obstacles and move safely.

>Tinkercad Simulation Link : https://www.tinkercad.com/things/5YxqABw7KUF-module-1/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=W6hVa6JMAMROEXonDKM2TQjKqo3hthfOXJyW8IzIi1M

>Code in text :
// Module 1 The Navigation Blindspot
// C
// defining pins

int led = 7;
int trigPin = 9;
int echoPin = 8;
int threshold = 100;
/* Threshold distance is the fixed distance limit that we set,
to decide when the system should react*/
/*If the distance is less than the threshold value limit, 
the system reacts*/

long duration;
int distance;

void setup(){
  pinMode(led, OUTPUT);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
  /*Serial.begin function is used to start communication between
  Arduino and computer*/
  /*9600 is the standard speed(bits per second)*/
}
  
void loop(){
    digitalWrite(trigPin, LOW); /*This ensures that the trigger pin
    is not interfered with any signals at the beginning*/
    delayMicroseconds(2);
     
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    /* 10 microseconds is the atleast time trigger pin has to be ON,
    so that the sensor keeps watching the signal pulse*/
    
    digitalWrite(trigPin, LOW); /*trigger pin is being turned off
    after 10 microseconds*/
    
    //Reading echo pin
    duration = pulseIn(echoPin, HIGH);
    /* pulseIn function is used to measure how long a pin stays
    in that particular state*/
    
    //calculating the distance
    distance = duration * 0.034 / 2;
    
    //Printing the distance on computer
    Serial.print("Distance : ");
    Serial.print(distance);
    Serial.print(" cm");
  
    // Checking the conditions
  if(distance > 0 && distance < threshold){
    digitalWrite(led, HIGH); // LED turns ON
  }
  else{
    digitalWrite(led, LOW);
  }
  
  delay(500);
}

