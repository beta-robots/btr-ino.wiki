This code reads the resitance (through a voltage divider) reported by an eTape liquid level sensor, from [MilonTech] (http://www.milonetech.com/) manufacturer. The program takes the mean over 1 second (10 readings), and illuminates a led bar according the sensed liquid level. The code can be adjusted by tunning the user parameters, the arduino pins and the electronic parameters (lines situated on the top of the file) which parametrizes the values of the electronics components used, as well as the number of LED bars to be illuminated and where components are connected to arduino board. 

<table style="margin: auto;">
    <tr>
        <td> 
<img style="width: 398px;" alt="liquidLevelDiagram" src="http://www.beta-robots.com/gitHubImgs/liquidLevelDiagram.png">
        </td>
        <td> 
<img style="width: 415px;" alt="liquidLevelSetUp" src="http://www.beta-robots.com/gitHubImgs/liquidLevelSetUp.jpg">
        </td>
    </tr>
</table>

### How to get the code
Move to your favorited folder and just clone the btr-ino repository:
```shell
$ git clone https://github.com/beta-robots/btr-ino.git
```
You will find the code at btr-ino/liquidLevel folder.

### About the voltage divider
eTape sensor readings are got through a voltage divider, so this point is critical in the final performance of the system. After a voltage divider, the arduino board will convert such voltage to a digital value through a 10bits Analog-Digital Converter (ADC). We can configure the reference voltage of the arduino ADC, which indicates the top voltage value to set all bits to 1, that is vd=vref -> ADC value = 1023 (2^10). 

Several design criterias are taken into account: 
* Use only one battery, for simplicity, portability, size, ... reasons.
* Use regulated voltage on the top of the voltage divider, to get more accurate readings.
* Use some of the arduino embedded regulated voltages (1.1, 3.3, 5.0), for simplicity reasons.
* Maximize the range in the voltage divider, in order to maximize the ratio volt/ADC-step.  
* Do not use extra circuitry to adapt the voltage value, such as operational amplifiers, to keep simplicity.

The next plot has been obtained with the [Scilab](http://www.scilab.org) script voltageDivider.sce (provided in the folder). This plot relates the maximum, minimum and range voltage at the voltage divider point, as a function of Rd. It can be seen that the best choice for Rd (maximizes range) is about 700 ohm. However, going a little bit on the right of the maximum, we loose very few optimality, but we can work with the ADC reference voltage of 3.3V, which allows the arduino to have much more resolution at the ADC side.

![Image: eTape voltage divider plot](http://www.beta-robots.com/gitHubImgs/eTapeVdivider.png)

### Contact 
You can report bugs or pose questions by mailing to devel[-AT-]beta-robots.com
