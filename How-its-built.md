## The Flippers
The flippers are 3d printed with a pole in the bottom of them to go through the cardboard.
<br/>
![](https://github.com/LucianPfister0/Pinball-Flippers/blob/main/flipper.PNG)
<br/>
## The Solenoids
The solenoids are being used to drive the flippers so the ball can be hit. They run on 12V and 2A. We used a 12v power supply that had the capability of 5A. When testing the current running through the solenoid I looked at the current with a multi-meter in series. The result I got was 2A exactly. The solenoids were mounted below the flippers so they could be driven from the bottom. We did this because we found it to be the most consistent and powerful for hitting the ball. The flipper was connected to the solenoid with a rubberband so that the solenoid could push freely with little friction. The rubberband pulled the flipper back when the solenoid retracted.
<br/>
![](https://github.com/LucianPfister0/Pinball-Flippers/blob/main/solenoid.PNG)
<br/>
## The Buttons
There are two buttons that are able to take 250V and 3A. This is great for this project because the little push buttons that we were originally going to use got hot after a period of use.
<br/>
![](https://github.com/LucianPfister0/Pinball-Flippers/blob/main/buttons.PNG)
<br/>
## The circuit
The circuit for this is very simple. The solenoids are in parallel with a flyback diode. The stripe of the diode is connected to the positive end of the solenoid node. The positive node is connected to 12V supply rail. The negative node of the solenoid is connected to the GND rail of the power supply. The button is connected in series between the solenoid negative node and the GND rail. Both flipper circuits are connected in parallel on the GND and 12V rails.
<br/>
![](https://github.com/LucianPfister0/Pinball-Flippers/blob/main/circuit.PNG)
