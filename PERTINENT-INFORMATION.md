# Sorting Robot
* #   INTRODUCTION
* Now a days automation is playing major role in many fields and disciplines .Robot is a machine that can perform some operation by taking an instructions in the form of program or some other signals.These robots are basically machines which can perform highly repetitive tasks better than humans.These robots are very much useful in every much useful in every fields.Automating many of the tasks in the industries may help to improve the efficiency of manufacturing system.

* ## PERTINENT INFORMATION
* Colour sorters are machines that are used on the production lines in bulk  production a industries.They separate items by their colours, detecting the colours of things that pass before them,and using mechanical ejection devices to divert items whose colours do not fall within the acceptable range or which are desired to form a separate group from the rest. They are mainly used in Grain(agricultural products)industry, Food industry,Diamond and mining industry, recycling.

* ### Sources of information:


* **https://www.instructables.com/id/Magical-Marble-Sorting-Machine/**
*  
* From this  references we got to know about the marble sorting  using a color sensor and arduino .We got to know about the block diagram of machine,design and components to be used.We also got to know about the counting of marbles after sorting.We also got to know about the links where we can get information about these components and their principles.


* **https://www.pobot.org/?lang=fr**

* From this reference we got to know about another design model which used conveyer belt for sorting the coloured objects.We got to know about the timing.Even we got to know about the time duration of making this project.


* **https://www.youtube.com/watch?v=4DbrWAGDADs**

* Here we got more information about usage of servo motors and  a  basic idea about sorting machine and detailed explanation about the project.


* **https://howtomechatronics.com/projects/arduino-color-sorter-project/**

*           This is a project where we can make arduino color sorter project using two servo motors and color sensor which is quite simple but easy to build .We should first make 3D model and design of colour sorter,even we got to know about the design ideas and also how to write a program.Here we got to clear idea about components and their working principle and design model.
* ## EXISTING SOLUTION
* The existing solutions for this problem
* #  1. Gravity based sorting
* ### Materials required
* plastic cups,craft sticks,paper,tape,glue,,scissors,A few dozen "small"marbles or plastic.A diameter of six millimeters or roughly1/4-inch,works well.

* ***

* ,A few dozen "large" marbles, plastic or wooden beads from a craft store.A diameter of 12 mm or roughly1/2-inch works well.
* It is unlikely that you will build a machine that works perfectly on the first try.In particular, some of the smaller marbles might roll too quickly across the grate while staying on the flat side of an side an craft stick,and never fall through one of the holes,so they wind up in the wrong up.There are multiple ways you could fix this.You can make the grate longer,to increase the odds that the small marbles will fall through a hole.You can tilt the craft sticks or put them on edge so the"flat" sides are not sitting horizontally,so the smaller marbles will always roll down towards the holes.You can put other craft stick pieces peripendcular to the rest of the grate to serve as obstacles,causing the marbles to bounce around as they roll down-again,increasing the odds that the small ones will fall through the holes.Once you improve your grate,you should be able to build a machine that can perfectly sort the large and small marbles.it can also help if you pour the marbles into the machine slowly instead dumping them in all at once.

* ![](https://user-images.githubusercontent.com/46948689/52175070-276c6800-27c4-11e9-91b1-54e9a5eaa85f.jpg)

* ***

* # 2.MARBLE SORTING
* ### Materials you will need:
* **The following littlebit components,used for the electronic part of the machine:**
* 1 usb power,1 dimmer, 3 servo's,2 adhesive shoes,3 servo accesories, 1 split wire,1 synth speaker,2 mounting boards,1remote infrared trigger,1 arduino leonardo, 1mp3 player, 1 number+bit,1 wall wart power adapter,5 bitsnaps,3 wires, MDF wood 6mm,white cardboard 1mm, wooden marbles 25mm, colour sensor adafruit TCS34725,set ofM3 bolts and nuts and washers, set of M3 standoffs,glue
## Step 1 Heart of the Machine
 ![circuit marble sorting](https://user-images.githubusercontent.com/46948689/52179773-5e626e00-2804-11e9-9194-80871e2ac4ff.jpg)

The colour sensor is connected via 12C and the GND and 5volt VCC connections on the front of the arduino.
12C is a very serial connection used for communication between the sensor and arduino
## Step 2 Working Principle
![circuit marble sorting2](https://user-images.githubusercontent.com/46948689/52179810-c5802280-2804-11e9-9801-05cc8279d02d.jpg)

The little arduino leonardo has three output connections,D1,D5 and D9.
D1 is used to activate the kick mechanism servo to send a marble into the sorting lanes.It is also reserts the marble counter.
D5 is used to set the storage selector servo in the right position, depending on the outcome of the colour sensor and it sets the hand pointer servo to point to the detected marble colour on the front of the machine.
D9 is used to show the number of marbles of a certain colour on the number bit, also located on the front.
D9 is used to show the number of marbles of a certain colour on the number bit, also located on the front
The littlebits arduino leonardo has three input connections.DO,AO and A1
In this machine only AO is used for the infrared remote detector which activates the final counting after the machine has stopped sorting.Via this connecting the whole machine is also powered with 5volt via USB power supply
## Step 3 Mechanism
I made a cardboard  selector to send the marbles into their storage lanes.Dimensions W*D*H 74*33*20 mm
with a sloped surface inside.The selector is glued on the circular servo accessory.I made it as small ascssble,adding too much weight on the servo made it jitter a lot.
Next I made a wooden and cardboard cylindrical device, the mechanism.It is glued to a circular servo accessory.When the servo is turned on, it catches a marble and kicks it into the cardboard selector from step1.
## step 4 Colour Sensor Principle
I made a wooden ramp with TCS34725 colour sensor inside. The marble, caught inside the mechanism lands on the top of the sensor so it can measure colour. It has a small piece of clear plastic on its surface to avoid blocking the marble on the hole where the sensor is located.
## step 5 Counting 
Behind a white cardboard background the number+bit and a servo are mounted.The servo is connected to a hand pointer which makes the small moves as the marble selector.This servo is connected to the circuit via a dimmer to adjust the angle of the hand pointer.The counter remembers the amount of marbles per colour is reset to zero when the final counting procedure is activated via the remote control
![marble sorting](https://user-images.githubusercontent.com/46948689/52179835-08da9100-2805-11e9-92a4-555d45d6dbe9.jpg)

### references
1.(SDA on the D2 input and SCL on the D3 input).You can check the ada fruit website for mare details on colour sensor.

2.www.instructables.com
* # 3.METAL SORTING
* ### materials required:
* 2pcs:30*30*1.5mm box section,500mm long.
* 1pcs:30*30*1.5mm box section,470mm long.
* ### Framing:
* 5pcs:20*20*3mm L-profile(angle iron)470mm long.
* 2pcs:30*20*3mm L-profile 720mm long.both ends are cut to 22.5 degree angle,both to same direction.(longer side is angled)
* 2pcs:30*20*3mm L-profile 390mm long.lower end 66 degree,upper 56.angles cut to opposite directions.
* 4 pcs steel sheets.465mm wide,212mm long ,i used 1,5 and 2mm sheets.(surplus)
* (bends 10mm lid,110mm vertical side,90(+2mm working allowance to vertical side)mm horizontal see the pictures)

* framing is made from 20*20*3mm and 30*20*3mm angle iron.
* 20*20*3mm parts are cut to length 470mm.same as the inner of the feets/stand.
* 20*20*3mm parts are cut to length 720mm,both ends are cut to 22.5 degree angle.(angles in same direction,wider side is angled.)
* 470mm long angle irons are tack weld between 720mm pieces with 100 mm interval.remeber to place 720mm long pieces mirrored,wider side in from both.
* first one is placed 300mm from the lower end ,all other with 100mm distance to each.(100mm distance from the corner to same corner to another angle iron.)
* when all parts were tack weld on their right placemen,i tilted them to the 22.5(or 77.2, depends from the measuring side)degree angle.(remember to check that structure is right angled after you have tacked the first parts)
* angle iron is raised above the sides,it might be look neater if those would be placed lower,but there is a reason why i did it thios way.this can be seen at end.
* then i weld parts together .used 2mm rod and 70A current(can't say is scale in my welder accurate or not)
* cleaned the welds with angle grinder,and weld all parts together .after tack welds,make sure that everything is nice,then weld structure together.


* ![download](https://user-images.githubusercontent.com/46928180/52175461-5be32280-27ca-11e9-9d5d-5b1f048b228f.jpg)


* ***
* # 4.colour sorting
* ### figure diagram:block diagram


* ![2](https://user-images.githubusercontent.com/46928180/52175504-f5123900-27ca-11e9-9a85-5d3b2d00f169.png)
* Prototype Design parameters the proposed system is designed for automic sorting of red or green or black coloured products.
* the prototype consists of two DC motors ,two conveyor belt,a PIC anda color sensing circuit using TCS230.DCmotors are used to control the conveyor belts. after integeration the programmed PIC and the TCS30 circuittry with structure of the model,we measure the  frequency of signals corresponding to each color by observing them on CRO.based on 34 international journal of research and innovation in science and technology volume 2:issue:2015 this study the timer delay value is adjusted by re-programming the PIC.The time required for the product to reach the container in separator placed on the second conveyor belt is also considered .L293D Hybrid IC is used to drive both in clockwise and anti clockwise direction,which provides the to and fro movement of the container of dimensions 9*30*7cm.Separator were used to create compartments of equal sizes meant for collecting objects of same colour .The end section of the DC motor(12V,30rpm),which is used to control the movement of second conveyor belt in order to position the separator according to the sensor output.The whole framework,excluding theDC power supply,weighed 1.5kg approximately and was27cm tall,35cm wide and 77cm long.
* ![3](https://user-images.githubusercontent.com/46928180/52175848-175a8580-27d0-11e9-8c93-615a896e691e.png)
* # 5.Arduino color sorter project
* ### Design

* ***


* All we need for this arduino project is one color sensor (TCS3200) and two hobbyist servo motors ,which makes this project quite simple but yet very fun to build it .in the first place ,using the solidworks 3D modeling software I made the design of the color sorter and here's its working principle:

* ***

* ![4](https://user-images.githubusercontent.com/46928180/52175914-3574b580-27d1-11e9-8f8e-a6e939bda7d1.jpg)

* -intially ,the colored skittles which are held in the charger drop into the platform attached on the top servo motor.
* -Then the servo motor rotates and brings the skittle to color sensor which detect its color.
* -after that the bottom servo motor rotates to the particular positionand then the top servo motor
* rotates again till the skittle drop into the guiderail.

* ***

* ## Building the Arduino color sorter 
* The material that i used for this project is a 3mm tick fiberboard .I redraw the partson thefiberboard according to the drawings and using a small hand saw cut all the parts to size.
* Once i got all the parts ready, i started assembling them.First assembled the outer parts using a glue gun.
* then using all-purpose glue i glued the two servo motors on their platforms and attached them to the assembly.
* After that again using a glue i attached the guide rail on the bottom servo motor as well as supports and the platform needed for the top servo motor
![5](https://user-images.githubusercontent.com/46928180/52178950-5f8e9d80-27fa-11e9-9157-94780c5c3506.jpg)

* next ,I inserted a switch and a power jack for powering the arduino with a 5V adapter and on the third platform i inserted the color sensor.I connected the components together according to the following circuit schematics:

![6](https://user-images.githubusercontent.com/46928180/52178985-d1ff7d80-27fa-11e9-8953-c12f45c4ddb2.png)

 ### Materials Required:
 1. TCS230 TCS3200 color sensor
 1. Arduino Nano
 1. Breadboard and jump wires
 1. servo motor
 1. switch
 1. power jack
* ## Arduino color sorter source code

 ***
 At this point,first We need to program the Arduino and then finish the assembly.
 After uploading the code i secured the Arduino Board using a glue gun.
 Then using atransparent plastic bottle i made the charge and together with the top part glued it to assembly and finished the project





 |   Sl.no   |    Parts Used      |     Mechanism    |   links   |
 |-----------|--------------------|------------------|-----------|
 |   1.      | Arduino(electronic)|The arduino board is a microcontroller Wi-Fi-Adapter:Wi-Fi is a high-speed internet connection and network connection without use of any cables of wires|https://www.instructables.com/|
 |   2.      |Colour sensor(Electronic)|It works by shining a white light at an object and then recording the reflected colour|https://www.instructables.com/|
 |   3.      |Servo motor(mechanical and electronic)|It is a motor that helps in rotating gear|https://www.pololu.com/|
 |   4.      |Stepper motor(electromechanical|It converts electrical power into mechanical power|https://www.elprocus.com/|
 |    5.     | Cables(mechanical)|These are connected with servo motors with computers|https://www.sabcable.com/|
                                        






