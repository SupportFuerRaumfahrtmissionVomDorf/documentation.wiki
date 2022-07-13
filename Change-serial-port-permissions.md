On connect the serial port under linux is only accessible for the root user. This UDEV Rules change it to be accessible for other users as well:


```
sudo mcedit /etc/udev/rules.d/50-myusb.rules

KERNEL=="ttyUSB[0-9]*",MODE="0666"
KERNEL=="ttyACM[0-9]*",MODE="0666"
```