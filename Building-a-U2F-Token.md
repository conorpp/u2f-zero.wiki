After [buying the parts](https://github.com/conorpp/u2f-zero/wiki/Parts-List), you can solder everything together like in this high res picture.  Notice that the red dot on the LED should be on the left side.  Two of the pins on the microcontroller have shorted traces.

![](http://i.imgur.com/aEoJxqC.jpg)

# Programming

You should be able to complete these instructions whether if you're on Windows, OS X, or Linux.

### Prerequisites

1.  First you should install [Simplicity Studio](http://www.silabs.com/products/mcu/Pages/simplicity-studio.aspx) from Silicon Labs.

2.  Install Python and pip.

3.  Install openssl and openssl development packages.

    ```
    # Ubuntu
    sudo apt-get install
    # Or use OS X equivalent or Cygwin on windows 
    ```


4.  Download project and python modules.

    ```
    git clone https://github.com/conorpp/u2f-zero.git
    cd u2f-zero/tools/u2f_zero_client
    sudo pip install -r requirements.txt
    ```

5.  If you're on Linux, some HID devices are only accessible to root.  So you will need to add a udev rule.

    * Open `/etc/udev/70-u2f.rules`
    * Add the following:

    ```bash
    KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="8acf", TAG+="uaccess"
    ```
    * Save and run:

    ```bash
    sudo udevadm trigger
    ```

### Configuring

First we need to configure the U2F token with a set up build.  This is to configure the ATECC508 secure element.

1.  Connect GND, C2D, and C2CK signals to your debugger/programmer device.  Use this for reference.  You also need to plug the U2F token into a USB port on your computer.

    ![](http://i.imgur.com/hO4rhoQ.jpg)

2.  Open up Simplicity Studio.  On the left, click "Refresh detected hardware."  The debugger you are using should show up.  Under the debugger, it should detect "EFM8UB11F16G-QSOP24."  If this doesn't happen, make sure you soldered it correctly.  If the debugger is clearly having issues, try resetting it using Silicon Lab's [reset utility](http://www.silabs.com/Support%20Documents/Software/usb_reset_utility.zip).

3.  Once detected, click on "Flash Programmer" and flash the device with firmware/release/SETUP.hex.

4.  Now open a terminal.  We will run a set of small scripts to get a generated public key from the U2F token
to use for attestation.  That public key will be included in the final build.

    ```
    # First let's compile the openssl C programs
    cd tools/gencert/
    make

    # Now we can generate a "CA" key pair that will sign our attestation key.
    # If you have a different key that you would like to use to sign, skip this step.
    cd ca/
    ./genca.sh

    # Now to lock ATECC508 configuration, pull public key, and create attestation certificate
    cd ../..
    ./setup_device.sh
    ```

    If you're on Cygwin/Windows, then it should go ahead and rebuild and reprogram.  If it works, you're done.

    If you're on Linux or OS X, then you will have to go to Simplicity Studio and build the project.  It will be
    different after running `setup_device.sh` because a new attestation certificate will be inserted into source.

    * Open Simplicity Studio
    * Click File -> Import
    * General -> Existing Projects into Workspace
    * Select root directory and choose the firmware/ directory
    * Finish
    * Build project and then program U2F Token with `firmware/release/u2f-firmware.hex`

If the LED is pulsing a green light then it is working.


