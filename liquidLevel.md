This code reads the resitance (through a voltage divider) reported by an eTape liquid level sensor, from [MilonTech] (http://www.milonetech.com/) manufacturer. The program takes the mean over 1 second (10 readings), and illuminates a led bar according the sensed liquid level. The code can be adjusted by tunning the user parameters, the arduino pins and the electronic parameters (lines situated on the top of the file) which parametrizes the values of the electronics components used, as well as the number of LED bars to be illuminated and where components are connected to arduino board. 

<table style="margin: auto;">
    <tr>
        <td> 
<img alt="liquidLevelDiagram" src="http://www.beta-robots.com/gitHubImgs/liquidLevelDiagram.png">
        </td>
        <td> 
<img alt="liquidLevelSetUp" src="http://www.beta-robots.com/gitHubImgs/liquidLevelSetUp.jpg">
        </td>
    </tr>
</table>

### How to get the code
Move to your favorited folder and just clone:
```shell
$ git clone https://github.com/beta-robots/btr-ino.git liquidLevel
```
