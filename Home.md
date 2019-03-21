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

Step 1.)Take new voltage output values from the lights sensors to be sure our data was accurate

Step 2.) Begin writing code in Arduino that would cause the robot to turn left when the left sensor saw black and vice versa
Step 3.) Trial and error method of problem solving to fix pieces of our code

Step 4.) Made adjustments to sensor value data within the code to allow the robot to run more smoothly


**Test Results**

No data collected, functionality. Arduino codes approved by Robby in person. Our robot had trouble following the curved surface of the tape. It seemed to work well going in one direction, but not the other for some reason. We believe this is due to the batteries slowly dying on the robot, which is affecting the speed when it goes around on the track. The other issue we were having was the changing ranges of our light sensors. We would get values, and then they would seem to change when we put our bot on the ground. It was a very frustrating process that delayed us for awhile. Our code was correct, it just did not seem to cooperate with our robot.


**Lab Questions**

The 1st half of the code is very similar to the last lab. Writing down the constants and the getting initial sensor values. We also start doing our if statements telling the robot how to behave whether it's over the black line or not.

<img width="393" alt="Screen Shot 2019-03-06 at 8 21 18 PM" src="https://user-images.githubusercontent.com/46762563/54484776-95339700-483a-11e9-9a19-7ef7344ba34b.png">


The 2nd half of code is all the else if statements. Telling the robot to go slightly left or right depending on what the light sensors picked up.  The last statement is when the robot is at the end of the track and needs to turn around. This is done by changing one of the wheel codes to spin the other way which will cause it to spin around. Then the process completely restarts back from the beginning code for the robot to go back around the track. 


<img width="401" alt="Screen Shot 2019-03-06 at 8 21 28 PM" src="https://user-images.githubusercontent.com/46762563/54484777-9a90e180-483a-11e9-9493-7e300e89edb7.png">



**Discussion**
During this lab, our group got the chance to experiment with our robot more in depth and see more accurately how it can pair with coding in Arduino. We continuously ran tests on the robot, determining the range of values that would print when the sensors were over the tile versus over the black tape. The cutoff between the two was generally around 4.20 V. We also discovered that the minimum output that caused the robot to move forward was around 60. Throughout the lab, our group had fun refreshing our programming skills and brainstorming to determine the most efficient way to code our robot to perform the tasks we were assigned. This lab was a it more challenging than the prior, because due to lack of quality materials and a subpar build of our robot, even though our code was checked and approved, it was miss or hit with the robot itself. During some trials, it would work great and carry out the code adequately, however, during some trials, the light sensors would misread, or the wheels would get stuck, or the batteries would start to die. These small malfunctions made the lab very frustrating when trying to successfully follow the black tape U. In the end, however, we did manage to have a few good runs. 


