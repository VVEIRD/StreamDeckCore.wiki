Welcome to the StreamDeckCore wiki!

The Project provides API access to any conneced Elgato Stream Deck (ESD) in java. _This project is not associated in any way with Elgato Systems._

The purpose of this wiki is to provide information on how to interact with the ESD.


***

# General

The ESD is connected as HID device. Key order is from top right to lower left. The software addresses these keys with the indexes 0 - 14, where 0 is the top right key and 14 is the lowest left key.

The ESD has some specific charasteristics processing images:

* Image size per key: 72 x 72
* Color scheme: BGR
* Images are drawn upside-down:

![](https://raw.githubusercontent.com/WElRD/StreamDeckCore/master/wiki/Image-order-normal-vs-%20esd.png)



