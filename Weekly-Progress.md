**1/4 - 1/9**
***
- Formed team and picked team name (Botnet), and agreed on team policies.
- Finished Imaging ODROID boards.

**1/11 - 1/15**
***
- Finished a defensive play for the simulation.
- Finished Body of Facts.
- Started working on an offensive play.  
**Current Problems**: 
In our Rush goal algorithm, we are having trouble getting the angle of the robot correct to point the ball to the goal. There are two cases: when the ball is moving towards the robot, and when its moving away from the robot. We know what the angles should be for each case but we are having trouble figuring out the direction that the ball is moving in.

**2/1**
***
Current Status
* One robot assembled - no movement/communication
* Successful communication with one roboclaw, spinning one wheel 
Short Term Goals
* Communicate with 2 roboclaws on the assembled robot

Methods to Decompose System. 
1. communicate with upper roboclaw - 1 motor, worked before
2. communicate with lower claw - 2 motors, not tested

Both roboclaws are now working, but M2 from the lower claw is not responding 
>>> roboclaw.M2Forward(129,0) --does nothing

FIX : I re-wired lots of stuff and now it works. I'm not sure the real problem, but it works with the top roboclaw powering 2 instead of 1. 

 

**2-19 - 2/26**
***
- Second Skills Competition
- Score Goal 
- Block Goal
- Create Testing Criteria

**2-27 - 3/19**
***

We managed to come up with a State machine implementation for our game Play. This state machine iterates through a bunch of states. There is a state for rushing the ball, correct the angle, attacking the enemy goal, rushing back to the our home goal, and defending the goal.

We realize that there is a lot of inaccuracy with the robot movement. It seems that the robot doesn't always hit the exact position, the gain and position values in the code need to be revised.

Also the kicker was constructed into the robot. It seems that the kicker is not working efficiently as the robot is not at the right distance from the ball when the kicker is initialized. The timing needs to be revised.

**3/20 - 4/10**
***

The last three weeks we encountered an unprecedented amount of difficulty. We have worked hard by putting in even more hours than we had previously into our robot. 

Starting about three weeks ago until one week ago our robot was experiencing unpredictable behavior. We were in the process of smoothing it’s movement and correcting our angle simultaneously with our movement function. This caused much confusion because for some time we thought the unpredictable behavior was caused due to our alterations. After much time we found that the cause was a physical issue different than the we had been looking for. Our tubing used to send air to the kicker was intravenously impeding one of our wheels to rotate. 

That issue was only discovered two weeks after it started. Which leads to this last week. We had been working on having two robots running at once. However that was giving us its own set of issue, including not being able to flash the OS onto the SD card. We decided at this point it would be best to only have one robot. In switching we had issues including wiring, damaged roboclaws, roboclaws only working with inverted encoders, internal screws catching on wheels, and other issues cause by attempting to fix the initial ones. 

**4/10 - 4/12**
***

* Finally Got Robot To Function as the first one was.
* Implemented Some Basic Collision Avoidance Algorithm