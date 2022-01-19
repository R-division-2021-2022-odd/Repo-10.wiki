# Coloured Cubes Sorting Machine
## Components needed and their mechanism:-

|Sl No.|Components or Parts used|Working Principle Identified|
|------|------------------------|----------------------------------------|
|      |Electronics/Mechanical|                                          
|1|Caster wheel|It is connected so that it can move by the end of caster wheel towards the direction of storage units.|
|2|Control Circuit|This contain arduino micro controller and servo motor and LEDs are connected to it.|
|3|DC motors|It helps the conveyor belt to drive towards the storage units.|
|4|arduino|Adruino Microcontrollers are integrated circuits where instructions can be recorded , which you write with the programming language that you can use in the Arduino IDE environment.|
|5|Servo motor|Servo motor is used to change the direction of conveyor belt towards different storage units.|
|6|LEDs|It will be used as indicator for different colour of storage units coloured according to the cubes.|
|7|IR sensor|It is the colour sensor whose role is to identify colours.|
|8|Hinge|Used as fixed support for conveyor belt.|
|9|Wooden Blocks|Attached with conveyor belt for as a support.|

# Overall Working:-

In this project our main focus is to separate different coloured product present on conveyor belt and collect it on different storage boxes.
conveyor belt is connected to a fixed support which is tilted at some angle.
Another conveyor is also connected whose one support is connected to hinge and on other support caster wheel is connected so that it can move by the end of caster wheel.
The colour product will start moving from 1st conveyor belt and a colour senser is connected above the 2nd conveyor belt whose role is to sense the colour of the product and sends command to the electronic circuit.
And that electronic circuit makes the caster wheel to move towards the direction of that coloured storage box.
There is a servo motor connected to 2nd conveyor belt which moves in the direction according to servo motor. Colour sensor is kept in square case that is open from bottom that is connected to the 2nd conveyor belt through a link.
There will be a control circuit which contain arduino micro controller. There will be 3 storage box for 3 different colours. We will use IR sensor as a colour sensor whose role is to identify colours. If there is a product in front of IR sensor then it's reflection will be shown on screen having some sensor values. These sensor value depends on object's colour.
If colour is light sensor value will be more. There are 3LED's i.e connected in series to control circuit which will be used as indicator for 3different storage units.
Servo motor is connected to control circuit and smps. DC motor is also connected to the smps for supply so that it can help the conveyor belt to drive.
It includes some lines of codes to control arduino. 

![Sorting Machine](https://content.instructables.com/ORIG/FZZ/X8CR/JZ2YWTNC/FZZX8CRJZ2YWTNC.png?auto=webp&frame=1&crop=3:2&width=819&height=1024&fit=bounds&md=7803ac5c2956769ae1ae5a3157ed20db)
![](https://content.instructables.com/ORIG/FIT/0CDS/JZ2YWUK3/FIT0CDSJZ2YWUK3.jpg?auto=webp&frame=1&crop=3:2&width=381&fit=bounds&md=37b9c6783f906e12032b21fb4bb618a3)

# References:-
1. ### https://www.instructables.com/Color-Sorting-Machine-Using-Evive-Arduino-Based-Em/
1. ### https://www.circuitschools.com/what-is-arduino-how-it-works-and-what-you-can-do-with-arduino/
1. ### https://www.youtube.com/watch?v=bYISNiiuy5c&t=163s
1. ### https://youtu.be/Jx78N6Wz-50


# Candies Sorting Machine
## NEED STATEMENT
* A candy factory is interested to introduce a new kind of candy packet which consists of the same colour of candy.For this they need a machine which sorts candies based on its colour.
* The different coloured gems can be assumed as tablets of different colour to be distributed to patients.

# INFORMATION COLLECTED BY VARIOUS SOURCES
|Sl.No.|Components or Parts used|Mechanism/working Principle Identified|Links|
|------|------------------------|--------------------------------------|-----|
|1|Cardboard|For making the body|https://www.instructables.com/Skittle-Sorter/|
|2|Wheel(gear like component)|It holds one candy in each slot and rotates with the help of a motor|https://www.instructables.com/Skittle-Sorter/|
|3|DC Motor|For rotating the wheel like structure|https://www.instructables.com/Skittle-Sorter/|
|4|Colour sensor|For sensing the colour of the candy|https://www.instructables.com/Skittle-Sorter/|
|5|Servo motor|Servo motor is used to change the direction of the final pathway which drops the candy in the appropriate box|https://www.instructables.com/Skittle-Sorter/|

# WORKING
The candies(unsorted) are kept in a bowl.This bowl has a hole at the bottom which lets only one candy to pass at a time.The hole is connected to a single file feed which is made of cardboard.This is wide enough to let only one candy pass at a time.After passing through this pathway the candy lands on a GEAR LIKE structure which rotates continuously with the help of a motor.After falling down from the wheel the candy reaches another pathway.There is a sensor beside this pathway.The sensor senses the colour of the candy and sends a signal to the second motor which is connected to another pathway.Based on the colour sensed by the sensor the motor rotates the final pathway which lets the candy to be dropped in the appropriate box.

# COST ESTIMATION
|Sl.No.|Components or Parts used|Cost|
|------|------------------------|----|
|1|2 servo motors|Rs.2x200=400|
|2|TCS3200 Colour Sensor|Rs.250|

![](https://b3van8qm1o7ou9d3b48qdhsg-wpengine.netdna-ssl.com/wp-content/uploads/2019/07/470px-Sorting_machine_assembly_view-5.png)

Fig. 1 Candy Sorting Machine[1]

![](https://www.electromaker.io/uploads/media-library/347296/conversions/EM---Skittle-Sorter---Apple-Dev-1080p.00_00_14_16.Still003-gallery-main--jpg-2x.jpg)

Fig. 2 Arduino skittle sorter machine[2]

# REFERENCES
[1].Samidha Verma.(May 4,2016).Skittles M&M’s sorting machine.Retrieved from https://www.engineersgarage.com/skittles-mms-sorting-machine/

[2].Arduino Skittle Sorter Machine - Kit.Retrieved from https://www.electromaker.io/kits/arduino-skittle-sorter-machine-guide



# Chillies Sorting Machine

|Sl.no| Components used| Mechanism| Link|
|-----|---------------------|----------|------| 
1.| Two servo motors, arduino ,5 volt battery, switch, breadboard, wires, color sensor(tcs3200), fibreboard|Initially, the red and green colored chillies that are held in the charger drop one at a time into the cardboard platform attached on the top servo motor. Then the servo motor rotates clockwise and brings the chilli to the color sensor which detects its color. After detecting the color the bottom servo motor rotates to the particular position to discharge the chilli and then the top servo motor rotates again till the chilli drops.![](https://howtomechatronics.com/wp-content/uploads/2016/07/Color-Sorting-Machine-Arduino-Project-Solidworks-Model.jpg)|https://howtomechatronics.com/projects/arduino-color-sorter-project/#Arduino_Color_Sorter_Drawings_for_Laser_Cut|
2.|Dc motor, dc jack, battery, spdt switch, speed controller, wires, cardboard disc, sorting disc, trays.|Nuts of different sizes are placed on a disc which is attached to a dc motor. A sorting disc is attached to the disc, remaining stationary. After connection, when the switch is turned on, the disc rotates discarding the nuts of bigger size first into its compartment and so on till the last size of the nuts.|https://youtu.be/8R0kYoGLE1c



# SORTING OF WOODEN PLATES

![bcahfg](https://howtomechatronics.com/wp-content/uploads/2015/01/Automatic-Sorting-Machine1.jpg)

## MATERIALS REQUIRED

|S.NO|COMPONENTS OR PARTS USED|MECHANISM/WORKING PRINCIPLE IDENTIFIED|LINKS|
|----|------------------------|--------------------------------------|-----|
|    | ELECTRONICS MECHANICAL                                        |     |
| 1  |POWER SUPPLY ALLIGNERS  |It is a sorting of Two types of wooden plates which has hole and other doesn't have.|https://howtomechatronics.com/projects/mechatronics-student-project/|
| 2  |ELECTRONIC CIRCUIT ROLLER| The plates are fed into the machine by hand, the roller aligns the plates to fall in the plate magazine one by one| 
| 3  |DC MOTOR PLATES MAGAZINE |When the plate reach the bottom of the sorter, it triggers a micro switch. When the switch is on, the LED turns on|  
| 4  |MICRO SWITCH| If the plate has a hole the photocell will receive more light and the motor will rotate to one side|
| 5  |PHOTOCELL| If the plate doesn't have a hole the photocell will receive less light and the motor will rotate to the other side|  
| 6  |LED| The machine uses PLC16F628A micro-controller and it is programmed using MikroElectronika|
 
### REFERENCE: https://howtomechatronics.com/projects/mechatronics-student-project/
