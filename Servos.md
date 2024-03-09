## Micro Servo SG90

cable colour|description
------------|-----------
orange      |PWM
red         |+5V
brown       |GND

## Servo numbers

![servo](https://github.com/cmioci/eye/assets/5063017/59372556-c024-4b71-aa15-5c627e0a5dc6)

servo #|description
-------|-----------
0      |EYES X
1      |EYES Y
2      |EYE DX LID UP
3      |EYE DX LID DOWN
4      |EYE SX LID UP
5      |EYE SX LID DOWN

## Calibrating your servos

Servo pulse timing varies between different brands and models. Since it is an analog control circuit, there is often some variation between samples of the same brand and model.  For precise position control, you will want to calibrate the minumum and maximum pulse-widths in your code to match known positions of the servo.

``` c
// Depending on your servo make, the pulse width min and max may vary you 
// want these to be as small/large as possible without hitting the hard stop
// for max range. You'll have to tweak them as necessary to match the servos you
// have!
#define SERVOMIN  125 // this is the 'minimum' pulse length count (out of 4096)
#define SERVOMAX  575 // this is the 'maximum' pulse length count (out of 4096)

/*
 * angleToPulse(int ang)
 * gets angle in degree and returns the pulse width
 * also prints the value on the serial monitor
 * written by Ahmad Nejrabi for Robojax, Robojax.com
 */
int angleToPulse(int ang){
   int pulse = map(ang,0, 180, SERVOMIN, SERVOMAX); // map angle of 0 to 180 to Servo min and Servo max 
   Serial.print("Angle: ");Serial.print(ang);
   Serial.print(" pulse: ");Serial.println(pulse);
   return pulse;
}
```

### Find the minimum
Using the example code, edit SERVOMIN until the low-point of the sweep reaches the minimum range of travel.  It is best to approach this gradually and stop before the physical limit of travel is reached.

### Find the maximum
Again using the example code, edit SERVOMAX until the high-point of the sweep reaches the maximum range of travel.  Again, is best to approach this gradually and stop before the physical limit of travel is reached.

### CAUTION !!!
Use caution when adjusting SERVOMIN and SERVOMAX. Hitting the physical limits of travel can strip the gears and permanently damage your servo.

## Converting from degrees to pulse length

The Arduino *map()* function is an easy way to convert between degrees of rotation and your calibrated SERVOMIN and SERVOMAX pulse lengths.  Assuming a typical servo with 180 degrees of rotation; once you have calibrated SERVOMIN to the 0-degree position and SERVOMAX to the 180 degree position, you can convert any angle between 0 and 180 degrees to the corresponding pulse length with the following line of code:

``` bash
pulselength = map(degrees, 0, 180, SERVOMIN, SERVOMAX);
```

## SERVO #0

![servo0](https://github.com/cmioci/eye/assets/5063017/bd86358c-d5af-460b-bffc-ba58449f2f4f)

## SERVO #1

![servo1](https://github.com/cmioci/eye/assets/5063017/914e9941-eea4-4f02-bb79-f0e407815b8d)



