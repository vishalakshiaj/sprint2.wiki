### Robot Finger

### Fabrication plan
We have used servo motor which are attached to the arms. The fingers are now fixed with the servo motors.  We have made the fingers with acrylic sheet of 2 mm thickness. The piano is fixed infront of the setup in order to play the music.



### Interaction aspects details
In this sprint, our robot is able to move its vertically. That is the finger of the bot is pressing the respective keys.
The function of pressing the keys is achieved by the usage of servo motors. The servo is adjusted to specific degree in order to move the finger in particular direction and angle.

### Program
#include<Servo.h>

Servo servo1,servo2;

void setup(){

servo1.attach(8);

servo2.attach(9);

}


void loop(){

servo1.write(0);

servo1.write(110);

servo1.write(0);

delay(1000);

servo2.write(110);

servo2.write(0);

servo2.write(110);

delay(1000);

}

### Subsystem photo
![](https://user-images.githubusercontent.com/47130866/57122706-44e9a780-6d9c-11e9-91ea-52e71fda6c15.PNG)