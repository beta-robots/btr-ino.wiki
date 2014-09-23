This sample moves [VEX-393](http://www.vexforum.com/wiki/2-Wire_Motor_393) or [VEX-269](http://www.vexforum.com/wiki/2-Wire_Motor_269) DC motors, using the [VEX motor controller 29](http://www.vexforum.com/wiki/index.php/Motor_Controller_29). It uses the [Servo library](http://arduino.cc/en/Reference/Servo) from arduino. The particularity is to set correctly the PWM cycle for such controllers. Figures below, show on the left how to connect your arduino to run the code sample, and on the right a picture of all hardware involved, including 7.4V battery, motor controller, VEX motor, arduino board, cables and an extra LED and resistor circuit to help understand motor turn sign. Green cable is transmitting the PWM signal from arduino to motor controller. 

![vexMotorDiagram.png](http://www.beta-robots.com/gitHubImgs/vexMotorDiagram.png)

![vexMotorSetUp.jpg](http://www.beta-robots.com/gitHubImgs/vexMotorSetUp.jpg)

### How to get the code
Move to your favorited folder and just clone the btr-ino repository:
```shell
$ git clone https://github.com/beta-robots/btr-ino.git
```
You will find the code at btr-ino/vexMotor folder.

### Contact 
You can report bugs or pose questions by mailing to devel [AT] beta-robots.com

