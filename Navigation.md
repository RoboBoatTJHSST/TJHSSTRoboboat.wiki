# All the information for the navigation systems

## Algorithms

[Video Demo](https://www.youtube.com/watch?v=iFxn_Ew1EVw)

Our year, the navigation challenge was navigating between red and green buoys. Overall, our approach was:
1. Find the closest red and green buoys (you can do this just by looking at the buoy sizes)
2. Use a weighted average (based on how large the buoys appear) to choose a point between the two buoys that you wish to travel to.
3. Turn until that target point is in the center of your FOV.

This was fairly performant, and is highly tunable, you can adjust the weighting function to whatever you want.

To send this to the boat, you essentially say the forward acceleration is constant, and that the tangential acceleration (which does all the turning), is calculated by accelerating at some chosen rate until the target point is in view. Then, you integrate this acceleration to get the desired velocity you want the boat to travel at. This is a necessary step, because the pixhawk only lets you send desired velocities and positions, not accelerations. From here you can use the DroneKit-Python API to send your commands to the Pixhawk.

## Simulator

*Insert diagram of camera.*
The essential part of our simulator was calculating the camera view. In essence, a camera scales down the y-distance of objects until the y-distance is equivalent to the frame distance. Thus, camera’s scale all objects by _y / Dcos(theta)_, as shown in the diagram. This is essentially all you need!

The position, velocity, and acceleration of the boat are computed using CAKE equations. Essentially, the acceleration is set based on your navigation algorithms. Then the velocity is computed through v_0 += acceleration * dt. Similarly, the position is computed using x_0 += v_0 * dt. This gets a bit more complex if you want to accelerate relative to the boat.

Insert diagram of like boat and projection stuff
The problem here is that acceleration in tangential and forward directions are no longer purely in the ihat and jhat directions. Thus, to figure out the net acceleration, we must project the tangential and forward accelerations into each direction, yielding the following set of equations: 
![image](https://user-images.githubusercontent.com/50377130/168827960-13620143-7820-48c0-82aa-d02da9b68b95.png)
![image](https://user-images.githubusercontent.com/50377130/168828038-10b2c80c-9b23-400f-9c3e-2adefccdbfe1.png)
You can use these accelerations to solve for the absolute velocity and position of the boat.

## Pixhawk + Pi

It can be rather tricky to get these two devices to talk to each other. The first step is making sure the serial port is enabled on the Raspberry Pi: **insert guide**. Once that’s set up, follow the below wiring diagrams:

[**Rpi pinout**]
[**Pixhawk pinout**]
Fully set up the pixhawk using qDroneControl or (whatever the other software is called). _Make sure everything is calibrated and connected._

Then in the code, using dronekit, run the following:

The baud rate MUST be [number].
If you’re getting heartbeat errors, check to make sure all the GPS is connected to the Pixhawk, and ensure everything is calibrated. If that doesn’t work, check [] in qGroundcontrol and ensure it’s [].

If you’re still getting heartbeat errors, get a logic analyzer from Mr. Gordon, and make sure that both the Rx and Tx pins are receiving data. This won’t fix your problem, but it will at least tell you if it's the Pixhawk or the Pi’s that is acting up, as only one of them will be transmitting or receiving before the connection is established.
