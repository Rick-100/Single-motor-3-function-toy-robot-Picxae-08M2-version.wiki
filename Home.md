
# Single-motor-3-function-toy-robot-Picxae-08M2-version wiki!

![](https://github.com/Rick-100/Single-motor-3-function-toy-robot-Picxae-08M2-version/blob/main/images/bots.png)


[Youtube link](https://youtu.be/iZyNret8acI)

[PrusaPrinters link](https://www.prusaprinters.org/prints/127213-single-motor-steerable-ir-controlled-robot-toy)

[Thingiverse link](https://www.thingiverse.com/thing:5224509)



This 3d printed project is a remote controlled toy robot that is driven by a single motor. It can move forward and steer left or right. The motor is an N20 gear motor. The battery is a 200 mah Eachine drone battery I got from Banggood. The remote control is a universal infrared remote unit set up to transmit 12 bit Sony codes. The ir commands are interpeted by a microcontroller and drive the motor through a L9110s motor driver. When the motor is driven forward it drives the selected wheels. When the motor is driven in reverse, it drives a cam assembly that cause the idler for each wheel to engage or disengage. A switch thats closed or opened by another cam is used to keep track of the position of the cams that engage the wheels. The single switch is the only feedback the mcu gets. The mcu just counts to keep track of which way it's moving. The system depends on being powered up with the cams set in the forward direction. It seems to work pretty well. I'm designing some other similar toys that will use the same system. I'll share them when they are finished.

 There are two versions of the mcu board. One uses an Attiny85 and the other uses a Picaxe 08M2. I used to do a lot with the Picaxe and it's a nice fit for this project. It's Basic language is less intimidating than the Arduino C++ language. It also contains built in commands for reading Sony ir codes. I will include links to the EasyEda schematics and boards for both versions. You can order the boards through JCLPCB, PCBWay, or any place you choose. I got 5 of each board from JCLPCB for a under 20 dollars. You just have to watch which shipping method you pick. The only surface mount component on the boards is the L9110s but it's it can be easily hand soldered. The resitors are all 1/8 Watt. The gerber files for having the boards maufactured will be on the Github for either the Picaxe ar Attiny board.You will need to zip them up  to send them to the pcb maufacturer. You can also open the project in EasyEda and get the zip files from there.

 You will need some special hardware for the build. The two 51 mm brass shafts are cut from 1/8 inch rod but 3MM should work. I used 1/8 inch brass welding rod from a Tractor Supply. The screws are 3MM X 20MM and 3MM X 12MM button head machine screws. I got them off Ebay.You may have to cut the two 3mm screws, that mount the board carrier to the frame, down to 10 mm. A 3.1 MM wheel collars for rc airplanes is used to make the switch cam easily adjustable. I will include a switch cam that doesn't need the collar in the STL files also. Some double sided tape for mounting the switch and pcb. A spring from ball point pen.Some small rubber bands. I found them next to the hair combs at Wal Mart. Super glue. A 3mm drill. A 6mm tap. O rings for tires. I got the O rings in an O ring kit fro Harbor Freight. The inside diameter is approximately 26 mm. Some female Dupont connectors to connect the switch and the motor to the controller board.

You can go here to open the project in the EasyEda editor or get the BOM:

[EasyEda link](https://easyeda.com/Rick100/ir_picaxe)

Schematic:
![](https://github.com/Rick-100/Single-motor-3-function-toy-robot-Picxae-08M2-version/blob/main/images/schem.png)

Board:

![](https://github.com/Rick-100/Single-motor-3-function-toy-robot-Picxae-08M2-version/blob/main/images/board.png)

### Another robot you can drive with this board.

![](https://github.com/Rick-100/Single-motor-3-function-toy-robot-Picxae-08M2-version/blob/main/images/for_spin_bot.jpg)

I've built another robot that has only 2 functions. It can drive forward or spin on it's axis for steering. For controlling this robot use the IR_motor_for_rev.bas files. It doesn't require the switch.

Here's a video of this version of the robot:
https://youtu.be/TWOMCni3EWI

[Thingiverse link](https://www.thingiverse.com/thing:5319413)

[PrusaPrinters link](https://www.prusaprinters.org/prints/151241-single-motor-2-function-steerable-ir-controlled-ro)


