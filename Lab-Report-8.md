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

1. 


# Results

# Discussion

# Conclusion 