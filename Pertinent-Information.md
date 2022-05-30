###  Automatic object sensing smart dustbin

1. Functions:
The Smart dustbin is a simple system designed using Arduino, Ultrasonic sensor and Servo motor, where the lid will automatically open itself upon the detection of human hand.
The lid of the dustbin stays closed, so that waste is not exposed (to avoid flies and mosquitoes) and when you want to dispose any waste, it will automatically open the lid.
It is a decent gadget which makes our surrounding clean and attractive.

2.Mechanism:
The main concept behind the smart Dustbin using Arduino is Object detection. The ultrasonic sensor is placed on the top of the dustbin's lid and when the sensor detects human hand, it will trigger Arduino to open the lid.

The smart dustbin uses an ultrasonic sensor to detect objects in front. It then sends the signals to Arduino Uno. The Arduino understands the signal and sends a signal to the servo motor which opens the flap on the top of the dustbin.

Firstly connect pin 1: Vcc to 5v(ultrasonic module)
                pin 1: Vcc to 5v(Arduino board)
                pin 2: Trig to 9(Arduino board)
                pin 3: Echo to 8(Arduino board)
                pin 4: Gnd to Gnd(ultrasonic module)
                pin 4: Gnd to Gnd(Arduino board)
then connect the LED positive terminal to 13 and negative terminal to Gnd on the Arduino board . All the other connections using mini gear servo are made.

3.List of all electronic and mechanical components:
* Arduino uno R3
* Ultrasonic sensor
* Mini gear servo
* 9V battery power plug
Flexible wire and double sided tapes are all required.

4.URL:
https://youtu.be/mHaeDoFOVX0

5.Images:
https://mail.google.com/mail/u/0?ui=2&ik=661f147d91&attid=0.1&permmsgid=msg-a:r4683651016688494572&th=180af486bd70a581&view=att&disp=safe&realattid=180af485ac2613f00901

## MEDICINE VENDING MACHINE 
|question| solutions|
|--------|----------|
|MODEL NAME| medicine vending machine|
|SOURCE/LINK|https://youtu.be/2iEwzeNC6vI|
|IMAGE|![image](https://user-images.githubusercontent.com/105209546/167699995-37a03545-af7a-4613-b950-ce55f7b9db2e.png)|
|PRINCIPLE |it senses the person/the object and vends/dispenses the medicine which they request for, it works through the programming of arduino and the actuator used is servo motor|
|COMPONENTS USED| arduino, Servo Motors, container, keypad, digital display, ir sensor, buzzer|
|USES OF THE MACHINE| it can be used in hospitals, or in home as well, it can assist all those illiterate and specially abled people|

## NEWS PAPER VENDING MACHINE
|Question |Answers|
|---------|------|
| Model name| News paper vending machine|
| IMAGE |https://eudl.eu/pdf/10.4108/eai.24-1-2018.2292389|
| Components used and their function| Metal compartment for storing, Coin intake machine, coin storage, Buttons . DC motors for lifting the stack, DC motors for pushing papers, IR sensors for sensing Newspapers. Photodiode and infrared sensors can be used to detect coin. While photodiode receives light from infrared, output voltage of photodiode is 3 volt and 0 volt when the light is closed by the coin. Motor to eject newspaper activated if the amount of coin inserted the machine is 5 coin of Rp 1000. Technology Programmable Logic Device (PLD) can apply as decoder binary to decimal with seven segment displays to count coin for 5 coin.