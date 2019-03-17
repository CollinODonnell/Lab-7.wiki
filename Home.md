Lab 7- Sensors and Feedback Control

By: Katelyn Rice and Collin O'Donnell

**Summary:** The purpose of this lab was to build upon our last lab. We learned the basics of coding our robot with arduino last lab. Now we will make the robot to a more complex task by following a curved black line, come to a stop, turn around, and repeat. Throughout the lab, it was a lot of troubleshooting to figure out the codes needed for the sensors. This lab required us to use our problem solving skills. In summary, this lab was constructed in order to allow us to become familiarized with the maximize the of arduino in a real life aspect. 

**Materials** 

Robot

Computer

MicroUSB cord

Arduino

Electrical tape on ground

**Assembly Procedures**

Step 1.) Gather all materials needed for lab, robot should already be built

Step 2.)  Power on robot


**Test Equipment**

Same as Materials

**Test Procedures** 

Step 1.)Use the multimeter to measure the output of the light sensors while being subjected to ambient light
Step 2.) Repeat measuring the output of the light sensors when subjected to flashlight as well as being covered
Step 3.) Repeat measuring the light sensor output using a multimeter while the robot is over top of the electrical black tape on the ground as well as the white tiles. Record the values
Step 4.) Create a program that reads the two previously mentioned sensor valued and displays them in separate columns on a serial monitor
Step 5.) Assign the code to read the value as an “X” when over the tape and an “O” when over the tile
Step 6.) Use Arduino codes to program the robot to move forward at three different speeds
Step 7.)Use Arduino codes to program the robot to go forward 10 feet, document the time taken
Step 8.) Use Arduino code to program the robot to travel 10 feet forward then 10 feet back
Step 9.) Finally, use Arduino codes to program the robot to drive straight for 5 feet and then stop when it senses the black electrical tape


**Test Results**

No data collected, functionality. Arduino codes approved by Robby in person. Our robot had trouble following the curved surface of the tape. It seemed to work well going in one direction, but not the other for some reason. We believe this is due to the batteries slowly dying on the robot, which is affecting the speed when it goes around on the track. The other issue we were having was the changing ranges of our light sensors. We would get values, and then they would seem to change when we put our bot on the ground. It was a very frustrating process that delayed us for awhile. Our code was correct, it just did not seem to cooperate with our robot.


**Lab Questions**

The 1st half of the code is very similar to the last lab. Writing down the constants and the getting initial sensor values. We also start doing our if statements telling the robot how to behave whether it's over the black line or not.

<img width="393" alt="Screen Shot 2019-03-06 at 8 21 18 PM" src="https://user-images.githubusercontent.com/46762563/54484776-95339700-483a-11e9-9a19-7ef7344ba34b.png">


The 2nd half of code is all the else if statements. Telling the robot to go slightly left or right depending on what the light sensors picked up.  The last statement is when the robot is at the end of the track and needs to turn around. This is done by changing one of the wheel codes to spin the other way which will cause it to spin around. Then the process completely restarts back from the beginning code for the robot to go back around the track. 


<img width="401" alt="Screen Shot 2019-03-06 at 8 21 28 PM" src="https://user-images.githubusercontent.com/46762563/54484777-9a90e180-483a-11e9-9493-7e300e89edb7.png">



**Discussion**
During this lab, our group got the chance to experiment with our robot. This is the first time we have actually gotten to write a significant amount of code in arduino and we used trial and error until we could problem solve and get our code to run properly, such as changing the delay or velocities. We continuously ran tests on the robot, determining the range of values that would print when the sensors were over the tile versus over the black tape. The cutoff between the two was generally around 4.20 V. We also discovered that the minimum output that caused the robot to move forward was around 60. Throughout the lab, our group had fun refreshing our programming skills and brainstorming to determine the most efficient way to code our robot to perform the tasks we were assigned. 

