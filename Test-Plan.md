**Background**

For our robots to be able to actually play soccer competitively, they have to have accurate data of what is happening on the field. This is where our Vision algorithms come in. Not only do we need to detect the static objects on the field like the position of the center and the goal, but more importantly, we have to track the movement of the ball and the opponent robots in real time. For that reason, we need very accurate field detection.

**Test Description**

In order to test our vision processing, we will be comparing the reported angle of the robot as seen by the overhead camera, with the angle we measure manually. In the future, we also plan to do this with the coordinate positions around the field to determine if the measured values correspond correctly with the actual position values. However, for the purposes of this test plan, we are focusing on the angles.

**Test Equipment Needed**
* Robot
* Workstation Computer with Vision Algorithm 
* Ceiling-mounted camera
* Tape Measure

**Measurement Technique**

First we will be measuring the detected angle of the robot itself. Each robot is equipped with a colored jersey, which is two symmetrical areas of a given color, each with a different length. Our vision algorithm uses the positions of these shapes to determine the front side of the robot. The front of the robot is the side where the kicker will be placed.  
To test whether the angle that the robot is facing is measured accurately, we will place the Robot at different angles in relation to the center: 0, pi/4, pi/2, 3pi/4, pi, 5pi/4, 3pi/2, 7pi/4, and 2pi. Then we will record the angles measured by the Vision code and see what the percentage of error in detection is.

**Expected Results**

We expect our field detection algorithms to detect the angles of the robots and the positions with percent error of < 5%. 

**Actual Results**

![AngleTest](https://github.com/YazanHalawa/RobotSoccer/blob/master/Images%20For%20Documentation/VisionAngleDetection.png)

_The statistical data from our trials is shown below:_

* Average Angle Error: 2.43 degrees  
* Average Angle Percent Error:  1.35%    
* Standard Deviation of Percent Error: 0.956%  

**Conclusion**

These tests have been designed such that we will be able to evaluate our robot's performance in specific design criteria. This will allow us to identify any shortcomings we may have in reaching our design specifications. By performing these tests we will assure that the robot is meeting the planned design and is able to achieve the desired capacities.
We have completed the results from our angle tests, and found that our angle accuracy was well within the desired bounds. Our average angle percent error with respect to a maximum of 180 deg error is 1.35%. These are great results and we believe will put us at an advantage. however as we have not tested our code against other teams, so depending on how they do, we might have to increase our accuracy.
We also plan to test the reported coordinates in a similar manner. We will place the robot ½ distance from the center, and the sidelines, and compare the ratio of the reported position from the camera. We will also repeat this for ¾ distance to the goal along the length of the field. 