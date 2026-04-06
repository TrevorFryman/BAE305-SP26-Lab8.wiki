# Laboratory 8 - Take Control: The PID Feedback Controller
* Trevor Fryman
* Cole Crumbaker

Date Submitted: 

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
Tuning the settings for the PID controller in the code was pretty straight forward. Using the different inputs available for tuning the car, we were able to properly get our car to level out at a distance of 15 cm away from an object. We did encounter a few challenged when we first tried to get the car to stop. Originally, our car did not stop before contact with the wall when it was in a forward motion. To fix this, we started to change the PID controls so that it would take far less time to change from moving forward to reverse. After this issue was fixed, we ran into another, where the car would switch too quickly and start bobbing back and forth between over and under 15 cm distance from the wall. To fix this problem, we changed our code again to get a much shorter time to achieve steady state. After all these changes were made, we got a final working product using the PID values of Kp=7, Ki=3, and Kd=2. These values allowed our car to stabilize at 15 cm whether it was released at the edge of the wall or very far away. Dr. Jarro confirmed with our build that it indeed was working as intended. 
# Discussion

# Conclusion 