This program, with the corresponding set-up, reads an incremental encoder through Arduino interrupt mechanism, and outputs, at 5 Hz, time stamped pulse counter and rotational rate. The program uses the A and B (quadrature) signals of an incremental encoder, model [Hohner serie11] (http://hohner.es/producto-fichas/serie-11/), to compute both values taking into account the sense of rotation.

<table style="margin: auto;">
    <tr>
        <td> 
<img style="width: 398px;" alt="encoderDiagram" src="http://www.beta-robots.com/gitHubImgs/encoderDiagram.png">
        </td>
        <td> 
<img style="width: 415px;" alt="encoderSetUp" src="http://www.beta-robots.com/gitHubImgs/encoderSetUp.jpg">
        </td>
    </tr>
</table>

### How to get the code
Move to your favorited folder and just clone the btr-ino repository:
```shell
$ git clone https://github.com/beta-robots/btr-ino.git
```
Then move to btr-ino/encoder:
```shell
$ cd btr-ino/encoder
```

### Serial Output
The output through the serial port of arduino is as follows:
```shell
[milliseconds from the start of arduino] [pulse counter following sense of rotation (#pulses)] [rotational rate (º/s)]\n
