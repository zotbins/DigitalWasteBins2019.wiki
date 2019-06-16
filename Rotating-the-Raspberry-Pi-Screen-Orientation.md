The digital displays that we use is a 40" TV screen and it is oriented into portrait position, so we need to change the orientation of the raspberry pi display. 
To do that you need to edit the boot config file:
1) `sudo nano /boot/config.txt`

2) Add this to the bottom of the file to rotate the display by 90 degrees: `display_rotate=1`
3) CTRL+X, then Y, then press ENTER to save. 
## Resources
[How to Rotate the Raspberry Pi Screen](https://www.raspberrypi-spy.co.uk/2017/11/how-to-rotate-the-raspberry-pi-display-output/)