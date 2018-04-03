### Shell Script to enable an external reset on the Rapsberry Pi

The Shell Scripts included in this Repository can be used to enable an external reset on the Raspberry Pi. Therefore a circuit was constructed, which makes use of two optocouplers to make a reset possible [Schematics](https://github.com/hcocos/Reset_Pi/blob/master/Reset_Pi.pdf). The Shell Scripts make an automated reset on the Raspberry Pi possible by using the command-line tool `ping` to monitor Raspberry Pis and reset them remotely by using the tool `ssh`. By using those two tools it is possible to operate the scripts without installing additional libraries.

![Test Environment](https://github.com/hcocos/Reset_Pi/blob/master/images/Testenvironment.jpg)