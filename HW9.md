For this assignment, you will enable the UART pins on the RPi Zero W, and write python code that converts a number that is read into an integer and echos it back. You can test this code with the USB to UART converter. Then, write code for the Pico that reads an integer from USB and writes it out of UART0, and prints to the computer an integer that is received with an interrupt. Connect the Zero to the Pico, open the Pico with ssh and the Pico on the computer, send the Pico an integer and see the integer get sent into the Zero and back into the Pico and back to the computer. Make a folder in your repo called HW9 with the Pico code, the python code running on the Zero (or a photo of the code since it is annoying to get off the Zero), and take a short demo video for Canvas.  

### Enable RPi Zero W UART

By default the Zero does not enable the UART. Solder wires into UART0 TXD (GPIO 14) and UART0 RXD (GPIO15) and a Zero GND ([Zero pinout](https://gpiozero.readthedocs.io/en/latest/recipes.html)). Connect to the USB to UART chip (TXD to RXD). ssh into the Zero. Use sudo raspi-config, item 3 Interface Options, I6 Serial Port, to disable the login over serial and enable the hardware UART. 

cd from root into the boot folder. use sudo nano to edit config.txt. At the bottom of the file, add enable_uart = 1.  

sudo nano into cmdline.txt, and remove console=serial0,115200 (or any reference to serial0 or ttyAMA0).  

This part might not be necessary, but possibly to also enable the UART, from in the boot folder, run  

sed -i -e "s/BOOT_UART=0/BOOT_UART=1/" bootcode.bin  

Now use sudo reboot to restart the Zero and sign back in using ssh.  

### Zero UART in python

This requires you to have installed the pyserial on the Zero using pip (from the previous assignment).  

Use nano to make a new .py file. Open the port /dev/ttyS0, and use readline() to get all letters read into a bytearray, and write to print out a string. write does not add a newline so you have to add that in. The timeout parameter is required and define how long the readline() will wait while looking for a newline.

```py
import serial
ser = serial.Serial(port='/dev/ttyS0', baudrate = 115200, timeout=1)
print("Serial open")
while 1:
    x=ser.readline()
    print(x)
    if len(x) > 0:
        num = int(x)
        print(num)
        ser.write((str(num)+ '\n').encode())
```

Open the USB to UART port with a baud of 115200. Enter an integer and press return, and the Zero should echo it back. You can add more error checking to detect non integers etc.

### Pico to Zero and back

Remove the USB to UART chip and connect the Zero TXD to the Pico RX and the Zero RXD to the Pico TX. Program the Pico to read from USB using scanf() to get an integer. Echo it back to the computer with printf(). Send it out over UART using UART_puts(). Add code to the on_uart_rx() function so that when a newline is received, printf() the previous characters that were collected as an integer.

As always, remember to properly shut down the Zero:  

sudo shutdown -h now

### References

This took me a long time! Hopefully I captured all the steps.  

References for next year (this is just for Nick to remember, you don't need to read these)  

[1](https://data.engrie.be/RaspberryPi/Raspberry_Pi_-_Part_10_-_Activating_Serial.pdf)

[2](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)

[3](https://redxef.at/knowledge_base/rpi0w/)

[4](https://www.raspberrypi.com/documentation/computers/configuration.html#enabling-early-console-for-linux)

[5](https://www.electronicwings.com/raspberry-pi/raspberry-pi-uart-communication-using-python-and-c)


