odroid@odroid:~$ python roboclaw.py  
''  
odroid@odroid:~$ python roboclaw.py  
'Roboclaw 2x5a v4.1.3\n\x00C'
odroid@odroid:~$ python roboclaw.py  
'Roboclaw 2x5a v4.1.3\n\x00C'

*****************NOTE BEGIN***********************  
runs python in shell  
***************** NOTE END ***********************   

odroid@odroid:~$ python  

Python 2.7.6 (default, Mar 22 2014, 23:30:12)   
[GCC 4.8.2] on linux2  
Type "help", "copyright", "credits" or "license" for more information.  


*****************NOTE BEGIN***********************  
load dependency for python shell  
***************** NOTE END ***********************  

>>> import roboclaw  
'Roboclaw 2x5a v4.1.3\n\x00C'  

*****************NOTE BEGIN***********************  
Tried to drive forward, but didn't work  
Maybe our wiring was wrong, maybe our address was wrong  

Configure Roboclaw to Mode 7 - 12ish ... 7 is the best for 1 claw  

***************** NOTE END ***********************  

>>> M2Forward(129,64)  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
NameError: name 'M2Forward' is not defined  
>>> roboclaw.M2Forward(129,64)  
>>>   
KeyboardInterrupt  
>>> roboclaw.M1Forward(129,64)  
  
*****************NOTE BEGIN***********************  
Read info from Encoder on the motor - as you spin by hand or drive the motor.   
We used this to read from the encoder to see if the roboclaw was connected correctly and stuff  
Encoder could work when motor is broken  
***************** NOTE END ***********************  
  
>>> roboclaw.resetEncoderCnts(129)  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
AttributeError: 'module' object has no attribute 'resetEncoderCnts'  
>>> roboclaw.ResetEncoderCnts(129)  
>>> roboclaw.readM2Encoder(129)  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
AttributeError: 'module' object has no attribute 'readM2Encoder'  
>>> roboclaw.readM2encoder(129)  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
TypeError: readM2encoder() takes no arguments (1 given)  
>>> roboclaw.readM2encoder(129)  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
TypeError: readM2encoder() takes no argueents (1 given)  

*****************NOTE BEGIN***********************  
Here we read the encoder, then spun the wheel then read again. negative means I spun the wheel backwards , then positive means I spun it forwards  
***************** NOTE END ***********************  
>>> roboclaw.readM2encoder()  
(0, 128)  
>>> roboclaw.readM2encoder()  
(-31501, 131)  
>>> roboclaw.readM2encoder()  
(-80734, 130)  
>>> roboclaw.readM2encoder()  
(-60035, 128)  
>>> roboclaw.readM2encoder()  
(-24073, 128)  
>>> roboclaw.readM2encoder()  
(-23378, 128)  
>>> roboclaw.readM2encoder()  
(-5185, 128)  
>>> roboclaw.readM2encoder()  
(11272, 132)  
>>> roboclaw.readM2encoder()  
(17944, 128)  
>>> roboclaw.M2Forward(128,127)  
>>> roboclaw.M2Forward(128,0)  
>>> roboclaw.M2Forward(128,10)  
>>> roboclaw.M2Forward(128,0)  
>>> roboclaw.ResetEncoderCnts(128)  
>>> roboclaw.ResetEncoderCnts(128)  
>>> roboclaw.readM2Encoder(128)  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
AttributeError: 'module' object has no attribute 'readM2Encoder'  
>>> roboclaw.readM2Encoder()  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
AttributeError: 'module' object has no attribute 'readM2Encoder'  
  
*****************NOTE BEGIN***********************  
One full spin, about 19820 ticks of the encoder  
***************** NOTE END ***********************  
>>> roboclaw.readM2encoder()  
(19809, 129)  
  
*****************NOTE BEGIN***********************  
Demonstrates that we set to 1000 tps, but then when we check it we measure close to that, but it is always changing  
***************** NOTE END ***********************  
>>> roboclaw.SetM2Speed(128,1000)  
>>> roboclaw.readM2speed()  
Traceback (most recent call last):  
  File "<stdin>", line 1, in <module>  
TypeError: readM2speed() takes exactly 1 argument (0 given)  
>>> roboclaw.readM2speed(128)  
995  
>>> roboclaw.readM2speed(128)  
964  
  
*****************NOTE BEGIN***********************  
Set to full speed forward . FULL DUTY CYCLE  
then read the tps from that  
***************** NOTE END ***********************  
>>> roboclaw.M2Forward(128,127)  
>>> roboclaw.readM2speed(128)  
229609  
>>> roboclaw.readM2speed(128)  
230005  
>>> roboclaw.readM2speed(128)  
230225  
>>> roboclaw.readM2speed(128)  
230129  
>>> roboclaw.M2Forward(128,0)  
>>> roboclaw.readM2pidq(128)  
(65536, 32768, 16384, 180000)  
>>> roboclaw.SetM2pidq(128,65536,32768,16384,230000)  
>>> roboclaw.SetM2Speed(128,19820)  
>>> roboclaw.readM2speed(128)  
19822  
>>> roboclaw.readM2speed(128)  
19831  
>>> roboclaw.readM2speed(128)  
19811  
>>> roboclaw.readM2speed(128)  
19827  
>>> roboclaw.readM2speed(128)  
19790  
  
*****************NOTE BEGIN***********************  
Brian Knows about this stuff  
***************** NOTE END ***********************  
For calibration:  
on this function:  
>>> roboclaw.SetM2pidq(128,65536,32768,16384,230000)  
the last parameter needs to be the max speed of the specific motor  
>>> roboclaw.readM2speed(128)  
230005  
this way each motor will be sent the proportion amount of power to meet the contol system wheel speeds output given desired position  

