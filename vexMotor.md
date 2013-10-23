This sample moves a [VEX-393](http://www.vexforum.com/wiki/2-Wire_Motor_393) or [VEX-269](http://www.vexforum.com/wiki/2-Wire_Motor_269) DC motors, using the [VEX motor controller 29](http://www.vexforum.com/wiki/index.php/Motor_Controller_29). It uses the [Servo library](http://arduino.cc/en/Reference/Servo) from arduino. The particularity is to set correctly the PWM cycle for such controllers. Figures below, show on the left how to connect your arduino to run the code sample, and on the right a picture of all hardware involved, including 7.4V battery, motor controller, VEX motor, arduino board, cables and an extra LED and resistor circuit to help understand motor turn sign. Green cable on the left picture is transmitting the PWM sigal from arduino to motor controller. 
<table>
    <tr>
        <td> 
<img alt="vexMotorDiagram" src="http://www.beta-robots.com/gitHubImgs/vexMotorDiagram.jpg">
        </td>
        <td> 
<img alt="vexMotorSetUp" src="http://www.beta-robots.com/gitHubImgs/vexMotorSetUp.jpg">
        </td>
    </tr>
</table>
