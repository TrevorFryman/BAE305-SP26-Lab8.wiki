# Laboratory 8 - Take Control: The PID Feedback Controller
* Trevor Fryman
* Cole Crumbaker

Date Submitted: April 6th, 2026

# Introduction

In this lab, you will experiment with the idea of PID control to stop your robot from running into a moving wall! The robot will be required to stay a certain distance from the wall at all times. The closer the wall is, the faster it should run away. The further it is away from the wall, the faster it should run towards it. But be sure to slow down the closer you get to the wall so the robot doesn't break its neck! In order to protect your robot, you will manually adjust the PID variables to find the sweet spot. 

## Materials
* SparkFun Inventor's Kit (Completed Robot)
> * RedBoard
> * Ultrasonic Sensor
> * Two Motors
> * Motor Driver
> * Battery Pack

# Methods

## Equipment 
* Computer with Arduino IDE

## Part 1 - PID Use
> This section will focus on modifying your code to implement a PID control using the distance read by the ultrasonic sensor.

1. Install __PID_V2 Library__ in your Arduino IDE.

a. Open Library Manager (Tools->ManageLibraries->search for PID_V2).

b. Install the latest library by Brett Beauregard.

2. Open your Robot's motor control sketch and modify it as follows:

a. Include the Library using (**#include <PID_v2.h>**).

b. Declare the following variables as type **double** at the start of your sketch: setpoint, measurement, output, Kp, Ki, and Kd.

c. Assign values to the following: setpoint (between 10cm and 20cm) and Kp (between 1 and 5). The rest get a value of 0.

d. Before the setup function, create the PID instance by using the code ** PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);**

>* _The & is to give the PID points (positions in memory) for the variables._

>* _The DIRECT parameter tells the PID that the process needs to be increased when the measurement is lower than the set point. REVERSE can be used when the process needs to decrease the output when the measurement is lower than the set point._

e. In the setup function, initialize the PID using the following:

**myPID.SetTunings(Kp, Ki, Kd);**

**myPID.SetMode(AUTOMATIC);**

> _The PID can also be set to MANUAL._

f. Inside the loop function, run the PID after calculating the distance using: **myPID.Compute();**.

g. Print out the setpoint, measurement, and output values to the serial port.

h. Verify your code and solve any compilation errors.

## Part 2 - Keep Your Distance
> In this section, you will implement the PID controller into your robot's movement.

1. Write a function that tells your robot to move forward or backward, depending on the distance that it reads.

a. The PID library returns an output value from 0 to 255. Therefore, you must create a function that takes this output and moves your robot forward or backwards, depending on the object's location. If the object is moving towards your robot too fast or it becomes too close, the robot should move faster than the object to avoid being squished like a bug. 

b. For a hint, use the _map function_ to adjust the PID output values of speed to -255 to 255.

**(map(variable, mineValue, maxValue, newminValue, newmaxValue))**

2. Tune your system by modifying Kp, Ki, and Kd. Test the system with your instructor.

## Part 3 - Wall follower (optional)

> In this section, you will modify the PID and ultrasonic sensor location to allow your robot to follow along the wall at a constant distance.

1. Modify your code so that the left and right wheels are able to spin at different speeds. 

2. Set the sketch so that the left and right speeds depend on the output of the PID

> Hint: Modify the map function and apply basic math

3. Tune the PID controller

4. Test the robot with your instructor. Try to get it to go as far as it can. 

# Results
 
Below is the final code with the parameters of the PID tweaked to make our robot work
``` cpp

#include <PID_v2.h> // Include added library to code

// Declare variables, allows for manual input as the robot is running 
double setpoint = 15.0;
double Kp = 7;
double Ki = 3;
double Kd = 2;
double measurement = 0.0;
double output = 0.0;
/********************************************************************/

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor
//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speed;               //the speed to travel in each directionconst int speedlow = 30;

const int trigPin = 6; // Pin that the trig is connected to.
const int echoPin = 7; // Pin that the echo is connected to.
float duration, D; // Duration: Length of soundwave, D: How far object is.
// float creates inputs for later on.

/********************************************************************************/

// Create the PID instance
PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, REVERSE);

void setup()
{
  // Intialize the PID
  myPID.SetTunings(Kp, Ki, Kd); 
  myPID.SetMode(AUTOMATIC);

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT); //set right motor output to pin 13 on arduino 
  pinMode(AIN2, OUTPUT); //set right motor output to pin 12 on arduino 
  pinMode(PWMA, OUTPUT); //set right motor speed output to pin 11 on arduino 

  pinMode(BIN1, OUTPUT); //set left motor output to pin 10 on arduino 
  pinMode(BIN2, OUTPUT); //set left motor output to pin 9 on arduino 
  pinMode(PWMB, OUTPUT); //set left motor speed output to pin 8 on arduino 

  pinMode(trigPin, OUTPUT); //set ultrasonic sensor trig output to pin 6
  pinMode(echoPin, INPUT); //set ultrasonic sensor echo input to pin 7

  Serial.begin(9600);   //begin serial communication with the computer

 
  
}

/********************************************************************************/
void loop()
{
  int x; //establish "x" as an integer
// tells when the ultrasonic sensor should calculate the distance for use in the PID
  digitalWrite(trigPin, LOW); //pin 6 voltage off
  delayMicroseconds(2); //wait 2 microseconds
  digitalWrite(trigPin, HIGH); //pin 6 voltage on
  delayMicroseconds(10); //wait 10 microseconds
  digitalWrite(trigPin, HIGH); //pin 6 voltage on
  duration = pulseIn(echoPin, HIGH); //establish variable "duration" from pin 7 received data
  D = (duration*.0343)/2; //calculate the distance in centimeters from input of pin 7
  delay(100); //wait 5 seconds 
  // Serial.println(D); //used to see if distance is printed correctly
  
  // Run PID after obtaining the distance
  myPID.Compute();
  // Print out variables established, this will allow you to see how long it takes the PID
  measurement = D;                    // to stabalize inturn giving you information on what
  Serial.print(setpoint);             // variables you need to adjust.
  Serial.print(", ");
  Serial.print(measurement);
  Serial.print(", ");
  Serial.print(output);
  Serial.print(", ");
  Serial.print(Kp);
  Serial.print(", ");
  Serial.print(Ki);
  Serial.print(", ");
  Serial.print(Kd);
  Serial.print(", ");
  ```
Below is the code used to complete part 2 of the lab manual

``` cpp
x = (map(output, 0, 255, -255, 255)); // change the PID min and max values to the motors min and max values
  Serial.println(x);                    // This will in turn change the speed at which the robot moves


    rightMotor(x);
    leftMotor(x);
 
}
/********************************************************************************/
void rightMotor(int motorSpeed)  //function for driving the right motor
{
  if (motorSpeed > 0)           //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);   //set pin 13 voltage to on
    digitalWrite(AIN2, LOW);    //set pin 12 voltage to off
  }
  else if (motorSpeed < 0)     //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);    //set pin 13 voltage to off
    digitalWrite(AIN2, HIGH);   //set pin 12 voltage to on
  }
  else                       //if the motor should stop
  {
    digitalWrite(AIN1, LOW);  //set pin 13 voltage to off
    digitalWrite(AIN2, LOW);  //set pin 12 voltage to off
  }
  analogWrite(PWMA, abs(motorSpeed)); //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed) //function for driving the left motor
{
  if (motorSpeed > 0)        //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH); //set pin 8 voltage to on
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  else if (motorSpeed < 0)   //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, HIGH); //set pin 9 voltage to on
  }
  else                         //if the motor should stop
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  analogWrite(PWMB, abs(motorSpeed));  //now that the motor direction is set, drive it at the entered speed
}
```
Once the following code was developed, we used the printed values to find and change what we needed to modify to allow our car to perform the desired task effectively. The following image shows the code used before the circuit and car was fully hooked up.

<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/2494fa08-790a-46cf-b057-859854e58192" />

Image 1: Implemented Code

The code mentioned and documented above was then hooked up to our car to test and replace values. The image below is the car we used to complete the project.

<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/e07a2083-35bd-4e4e-aaa2-6c40c5bde69d" />

Image 2: Finished Car


# Conclusion 
Tuning the settings for the PID controller in the code was pretty straight forward. Using the different inputs available for tuning the car, we were able to properly get our car to level out at a distance of 15 cm away from an object. We did encounter a few challenged when we first tried to get the car to stop. Originally, our car did not stop before contact with the wall when it was in a forward motion. To fix this, we started to change the PID controls so that it would take far less time to change from moving forward to reverse. After this issue was fixed, we ran into another, where the car would switch too quickly and start bobbing back and forth between over and under 15 cm distance from the wall. To fix this problem, we changed our code again to get a much shorter time to achieve steady state. After all these changes were made, we got a final working product using the PID values of Kp=7, Ki=3, and Kd=2. These values allowed our car to stabilize at 15 cm whether it was released at the edge of the wall or very far away. Dr. Jarro confirmed with our build that it indeed was working as intended. The way that a PID can make corrections and change to fit a desired outcome is something that is very applicable to almost any system in real world mechanics and regulators. The different exampled learned in lecture, such as the drone height and temp. vat helped visualize how these systems might work in the real world.