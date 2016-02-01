Feb 1 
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

 