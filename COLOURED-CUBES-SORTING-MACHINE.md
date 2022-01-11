
# Components needed and their mechanism:-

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