We want to help to describe the way to drive the MOTOR BLAC for Brusless AC. Some good inspiration are found in the drone business to have an control independent for each motor and a PCB board that communicated in PWM to the ESC for the speed of the rotation and the sence.

## 2 WHEELS WITH MOTORS: 
![2 MOTORS ](https://www.wikitransport.cc/sign/Schema-SpeedControl-2-Motor.png)
## Multi WHEELS WITH MOTORS: 
![Multi MOTORS ](https://www.wikitransport.cc/sign/Schema-SpeedControl-N-Motor.png)

## the codification

the bus internally used for command is 2 bytes: 

* 4 bits: code of working (1000 Mode normal without control speed, 1001 1000 Mode normal with control speed)
* 5 bits: SSC address ( 0 to 15)
* 8 bits: 0 to 255 , with 127 neutral , above ( turn right) , under ( turn left) 