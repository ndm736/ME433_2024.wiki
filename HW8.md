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

### 1 - Install an OS on the microSD card

### 2 - Boot the OS (twice)

### 3 - Connect to the internet

### 4 - Connect over the internet with SSH

### 5 - Update

### 6 - Install pip

### 7 - Run python

### 8 - Add an LED and button

For this assignment, get your RPi Zero W to read a button and if it is pushed, turn on an LED, otherwise turn off the LED. Nothing to do in git for this one, make a short video demo and upload to Canvas for HW8.


