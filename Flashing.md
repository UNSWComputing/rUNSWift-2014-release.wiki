## Installing the OS

General notes:
 * If you are downgrading, you MUST use the factory reset method (the link below). You can use the factory reset method either way, it'll just be slower than the alternative.
 * rUNSWift is using the 1.14.5 opn.

Go here to flash using the factory reset method:

https://community.aldebaran-robotics.com/doc/1-14/software/naoflasher/rescue_nao_v4.html

You will need a usb with the image flashed.
 * To setup a usb, you will need to download the **opn** and also **naoflasher** from Aldebaran's website.

1. Insert the USB stick into the back of the robots head.
2. Press and hold down the button on the chest of the robot until it lights up blue.
3. Leave until it completes.

This is just a guideline - if this exact behaviour doesn't happen, there may not be anything wrong.

## Initial Code Setup

You should have your codebase set up (if not, go to [[Getting Started]]). Now, run the following commands:
 1. `nao_sync -s <robot>`. Enter the password for the robot when asked to, and enter the root password (root) when asked to. Wait for it to restart afterwards.
 1. `nao_sync -ar <robot>`
 1. `nao_sync <robot>`

This will set up ssh keys and load libagent and rUNSWift. You can now run the rUNSWift code via chest button presses or by ssh-ing in.

Verify that the code works - you're done!

### Wifi Note:
Syncing with nao_sync -s will replace connman with an init script that sets the wifi details manually. If you are running into problems with this, run these commands to undo it and restart the robot.

    ```
    sudo rc-update del runswiftwireless default
    sudo rc-update add connman boot
    ```

You can then control the wifi through the nao's web interface.
_________________________________________________

## Alternative flashing methods

 1. rsync the opn file to the robot
 1. `nao-autoflash file.opn` on the robot
 1. `sudo shutdown -h now` on the robot
 1. Turn on and update the firmware.
   1. NAO V4.0: press and hold the robot Chest button for about 5 seconds until it gets blue.
   1. NAO V3.x: press the robot Chest button.
   1. Ear LEDs shows the progression

or

 1. scp opn file to /var/persistent/.image
 1. reboot the robot.
 1. wait for echoing beeping sound.
 1. reboot the robot.