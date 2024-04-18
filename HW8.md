In general, embedded systems have microcontrollers - CPUs with memory and peripherals on the same silicon die. A microprocessor is a CPU without flash and RAM, connected to a motherboard like a printed circuit board for connections to the necessary components to make it a computer. The PIC32 and RP2040 are microcontrollers, and plenty capable for embedded systems. But sometimes you need a little more oomph, especially for applications that involve large amounts of memory, like using high resolution displays, cameras, or server systems.  

We will use the [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) [single board linux computer](https://en.wikipedia.org/wiki/Single-board_computer). An SBC is somewhere between a computer and a microcontroller. It is smaller, less expensive, uses less power, and is less upgradeable than a traditional desktop computer. It is larger, more expensive, uses more power, and the design is more flexible with resources than a microcontroller.  

Perhaps the largest difference between a microcontroller and a microprocessor board is that the microprocessor runs an [operating system](https://en.wikipedia.org/wiki/Operating_system). An OS provides access to low level peripherals using driver functions. The OS can prevent user code from accessing certain functions or areas of memory. In this way applications can be created that are abstracted from the hardware. The drivers take care of managing the peripherals, memory, and time management when running multiple applications.  

The RPi Zero W uses a [Broadcom BCM2835 microprocessor](https://www.raspberrypi.com/documentation/computers/processors.html) featuring a 20 year old ARM1176JZF-S CPU! The processor runs at 700 MHz, has 512 MB of RAM, and uses a microSD card as a hard drive. The [schematic](https://datasheets.raspberrypi.com/rpizero/raspberry-pi-zero-w-reduced-schematics.pdf?_gl=1*1dkn59x*_ga*MjA2NDM5OTIzNi4xNzAzNzIxMDM2*_ga_22FD70LWDS*MTcxMzQwMTk4NC4yOC4xLjE3MTM0MDIxMTIuMC4wLjA.) shows a relatively simple design, with microUSB and miniHDMI ports, bluetooth and wifi.  

Why are these boards so popular? The [pins are broken out!](https://cdn.sparkfun.com/assets/learn_tutorials/6/7/6/PiZero_1.pdf) UART, I2C, SPI, digital IO, PWM! No ADC unfortunately.  

Now there are some very powerful microcontroller boards out there, like the [Teensy 4.1](https://www.pjrc.com/store/teensy41.html), which is 600 MHz and typical microcontroller peripherals, but only 1 MB RAM, and no wireless. The main difference? The RPi Zero W is $10, the Teensy 4.1 is $30. There are some hidden costs to the Pi, like needing a microSD card, but even then the price is hard to beat.  

Ok, enough about the specifications. How do you get the RPi Zero W to do something?  

1. Install an OS on the microSD card
2. Boot the OS (twice)
3. Connect to the internet
4. Connect over the internet with SSH
5. Update
6. Install pip
7. Run python
8. Add an LED and button
9. Add python file 
10. Shutdown when you are done

Once again, the Raspberry Pi documentation is not great, but mostly because they offer too many products and the tutorials aren't kept up to date. In fact, [some argue](https://www.xda-developers.com/is-raspberry-pi-losing-its-spirit/) Raspberry Pi could use a refocus on their mission of education, rather than building [faster](https://www.raspberrypi.com/products/raspberry-pi-5/), more powerful and more expensive SBCs.  

Some other notes before getting started:  

* The RPi Zero W has a miniHDMI port, but in general isn't good at pushing pixels, se will not have it do any graphics. Instead, we will be installing a "headless" version of the OS, and all interfacing will be through UART or wireless SSH.  

* The board does not have a power button or a shutdown button. Plug it in and it will boot, unplug it without calling the shutdown function and you may corrupt the microSD card (yikes).  

* This is the first time I'm doing this! I don't know how fragile the boards are, so try not to short / apply high voltages / bend the ports too much.  

### 1 - Install an OS on the microSD card

Download and install the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to put the OS onto the SD card using your computer. Run the program.  

For Raspberry Pi Device, select RASPBERRY PI ZERO.  

For Operating System, from Raspberry Pi OS (other) select Raspberry Pi OS (Legacy, 32-bit) Lite.  

For Storage, select the microSD card (~30 ish GB).  

Select NEXT, the EDIT SETTINGS.  

In the GENERAL tab:  

Check the box for Set hostname, make it something you will recognize.  

Check the box for Set username and password, set them and remember them!  

Check the box for Configure wireless LAN. For SSID, enter the name of the wifi network you will join. In the lab, I have setup a network called me433 with the password advancedmechatronics (don't tell NUIT). If you are going to do this at home, use your home network. eduroam and device.northwestern won't work.  

Check the box for Set local settings.

In the SERVICES tab:  

Check the box for Enable SSH and Use password authentification.  

Click SAVE, and YES, and YES. The program will install the OS on the microSD card, it take a few minutes.  

### 2 - Boot the OS (twice)

There is only one LED on the RPi Zero W. It is controlled by the CPU, and in general blinks when the CPU is busy. The first time you power up the board, the OS will take a while to run some first-time-only functions, taking about 3 minutes to settle down. Plug your microSD card into the board, then plug in the microUSB cable into the PWR IN port to power the board. After the LED settles down, unplug the board and plug it back in, and after about 30 seconds it should be ready to talk to.  

### 3 - Connect to the internet

The board should automatically connect to your SSID with the password you supplied. If you have access to your router, you can see what computers are attached, and see the raspberry device. If your computer is on the same network, you should be able to ping the device, using 

ping hostname.local  

where hostname is the name you entered in the Raspberry Pi Imager program.  

### 4 - Connect over the internet with SSH

If the ping works, you can log into the board using 

ssh username@hostname.local  

using the username and hostname you set.  

You should then be asked to enter your password. If that works, congratulations! You've got control of a remote SBC. What can you do? Try:  

* whoami - The reply should be your username.
* pwd - Where are you?  
* ls -lh - What is in the folder and file attributes?  

### 5 - Update

Get the most recent OS updates, just the first time you run, using

sudo apt-get update  
sudo apt-get upgrade  

These can take a few minutes, remember this is probably the slowest computer you've ever used.

### 6 - Install pip

We will be using python on the RPi Zero W, and probably some external libraries. For some reason, pip, the program used to add more libraries from the internet, is not installed. So install pip using  

sudo apt install python3-pip  

Double check that it is installed with  

pip --version

(why does this take so long?)  

At some point we will want to talk over the UART, using the pyserial library. Add it with  

sudo pip install pyserial  

### 7 - Run python

Open python by typing  

python  

Test python by importing time, looping for i from 0 to 9 printing i with a one second delay per loop.  

Exit python with  

exit()

### 8 - Add an LED and button

The OS comes with a python library for controlling the pins called [gpiozero](https://gpiozero.readthedocs.io/en/latest/).  

[Pin numbers](https://gpiozero.readthedocs.io/en/latest/recipes.html) work like the Pico, pin GP17 is controlled with the value 17, not the physical pin number 11.  

The button variable type includes an internal pullup resistor, so button circuits only need to be connected to ground.  

Solder wires into pins 38, 39, and 40, to get access to GPIO20, GND, and GPIO21.  

In your breadboard, add an LED from GPIO20 to a 330 resistor to GND. Add a button from GPIO21 to GND.  

### 9 - Add python file

You can make a python file using the program nano by typing  

nano  

You can exit with  

control-x  

You can save with  

control-o  

You can open a file with  

nano filename.py  

You can run your file with  

python filename.py  

No mouse, nothing fancy! Maybe we can get access with VS Code later.  

### 10 - Shutdown when you are done

After completing the demo video, safely shut down the OS using  

sudo shutdown -h now  

before removing power.  

For this assignment, get your RPi Zero W to read a button and if it is pushed, turn on an LED, otherwise turn off the LED. Nothing to do in git for this one, make a short video demo and upload to Canvas for HW8.


