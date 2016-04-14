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


