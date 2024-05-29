
The bottom left of the PBC I designed as the base of the robot contains the voltage regulator to generate 5V from the battery pack:  
![](https://github.com/ndm736/ME433_2024/blob/main/images/pcb_motherboard.png)

Here is the relevant portion of the circuit diagram:  

![](https://github.com/ndm736/ME433_2024/blob/main/images/regulator_sch.png)

But I missed a wire:  

![](https://github.com/ndm736/ME433_2024/blob/main/images/pcb_oops.png)

The voltage regulator is a surface mount part. You can use surface mount:  

![](https://github.com/ndm736/ME433_2024/blob/main/images/smd_regulator.jpg)

Or through hole components:  

![](https://github.com/ndm736/ME433_2024/blob/main/images/thru_regulator.jpg)

To fix my missing wire, add your own wires to complete the connection, and give yourself a few extra 5V holes:  

![](https://github.com/ndm736/ME433_2024/blob/main/images/smd_freenwires.jpg)  

![](https://github.com/ndm736/ME433_2024/blob/main/images/thru_greenwires.jpg)  



