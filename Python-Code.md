Python Code:

#!/usr/bin/env python
from rrb3 import *

r2 = RRB3(9, 6)
L1 = False
L2 = False
r2.set_led1(1)
r2.set_led2(0)

while (True):
    key = raw_input("wasd = Movement: ")

# Testing the Pi Motor shield
    if(key == 'j'):
        r2.set_led1(L1)
        L1 = ~L1
    if(key == 'l'):
        r2.set_led2(~L2)
        L2 = ~L2

# movement commands
    if(key == "w"):
        r2.forward(5,1)
    if(key == "ww")
        r2.set_motors(1,0,1,0)  #set_motor(motor1_speed, direction1, motor2_speed, direction2)
    if(key == "s"):
        r2.reverse(5,1)
    if(key == "ss")
        r2.set_motors(1,1,1,1)
    if(key == "a"):
        r2.left(5,1)
    if(key == "aa)
        r2.set_motors(.5,0,1,0)
    if(key == "d"):
        r2.right(5,1)
    if(key == "dd")
        r2.set_motors(1,0,.5,0)
