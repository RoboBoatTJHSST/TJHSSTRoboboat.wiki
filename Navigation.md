# All the information for the navigation systems

## Algorithms

[Video Demo](https://www.youtube.com/watch?v=iFxn_Ew1EVw)

Our year, the navigation challenge was navigating between red and green buoys. Overall, our approach was:
1. Find the closest red and green buoys (you can do this just by looking at the buoy sizes)
2. Use a weighted average (based on how large the buoys appear) to choose a point between the two buoys that you wish to travel to.
3. Turn until that target point is in the center of your FOV.

This was fairly performant, and is highly tunable, you can adjust the weighting function to whatever you want.

To send this to the boat, you essentially say the forward acceleration is constant, and that the tangential acceleration (which does all the turning), is calculated by accelerating at some chosen rate until the target point is in view. Then, you integrate this acceleration to get the desired velocity you want the boat to travel at. This is a necessary step, because the pixhawk only lets you send desired velocities and positions, not accelerations. From here you can use the DroneKit-Python API to send your commands to the Pixhawk.