Trouble with sn3218 / piglow? Follow these steps to get up and running...

The sn3218 chip at the heart of the piglow uses i2c to communicate, therefore the Raspberry Pi needs to support the protocol. Unfortunately in some versions of Raspbian, this feature is off by default.

If you haven't got the i2c-tools package installed, run
```
$ sudo apt-get install i2c-tools
```
Next, we're looking for signs of life:
```
$ i2cdetect -l
i2c-1   i2c             bcm2835 I2C adapter                     I2C adapter
```
If `i2cdetect` shows nothing, we need to enable i2c support. Run `sudo raspi-config`, then choose `Interfacing Options`, `Enable/Disable automatic loading of I2C kernel module`, `Would you like the ARM I2C interface to be enabled?` **Yes**. This setting both updates /boot/config.txt for next time, and loads the necessary kernel modules.

Note that as the sn3218 supports only write operations, it cannot be detected by `i2cdetect`.