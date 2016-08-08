# Overview

This example uses swept-frequency capacitive sensing to identify how someone is grasping an object or touching a surface. It's a version of the [Touché project](https://www.disneyresearch.com/project/touche-touch-and-gesture-sensing-for-the-real-world/) by Ivan Poupyrev et al. We're using an [Arduino circuit by DZL](http://dzlsevilgeniuslair.blogspot.se/2012/05/arduino-do-touche-dance.html) and started from [code by Mads Hobye](http://www.instructables.com/id/Touche-for-Arduino-Advanced-touch-sensing/?ALLSTEPS). 

# Circuit

We're using the following circuit. The labeling of the Arduino pins is a little confusing. The 10K resistor at the top is connected to digital pin 9 of the Arduino (labeled as pin 22 in the diagram); the 1M resistor is connected to analog input pin 0 (A0) (pin 7 in the diagram).

![Touché circuit.](https://cloud.githubusercontent.com/assets/405058/17348588/ff6d94f6-58cb-11e6-9ad5-e218bba4c5ab.jpg)

![Touche Circuit Photo](https://cloud.githubusercontent.com/assets/405058/17499238/016ca6ca-5d81-11e6-92b7-3d0bcf0dc0c4.jpg)

Components: [100 pF capacitor](https://www.digikey.com/short/3mz374), [10 nF (10,000 pF) capacitor](https://www.digikey.com/short/3mz3t7), [10 mH inductor](https://www.digikey.com/short/3mz3t9), [1N4148 diode](https://www.digikey.com/short/3mz3tr), 10K resistor, 3.3K resistor, 1M resistor.

# Arduino Code

**Input Only**

We've modified Mads's code to create an Arduino example that generates different frequencies on pin 9 and, for each, measures the capacitive on analog input 0. These are sent over serial to ESP.

Download: [https://raw.githubusercontent.com/damellis/ESP/master/Arduino/Touche/Touche.ino](Touche.ino)

**Input and Output**

We've also made a version that receives predictions from ESP and turns on an LED that correspond to the prediction. To use, connect LEDs to pins 2, 3, and 4.

Download: [https://raw.githubusercontent.com/damellis/ESP/master/Arduino/Touche_LEDs/Touche_LEDs.ino](https://raw.githubusercontent.com/damellis/ESP/master/Arduino/Touche_LEDs/Touche_LEDs.ino)

# ESP Example

We're using the user_touche.cpp example in the ESP download. For the moment, there's no pre-compiled binary for this example, so you'll need to compile ESP from source. See the [installation instructions](https://github.com/damellis/ESP/). Be sure to uncomment the `#include "examples/user_touche.cpp"` line in user.cpp (and comment out any other #included example).

# Usage

This example looks for different configurations of capacitance. Remember capacitance is created by proximity between two conductive surfaces or objects. So you might alligator clip to a conductive object like a metal tray, the water in some container, a plant, a banana, etc. (The alligator clip goes one of the legs of the 10 nF capacitor to the object, as shown in the circuit diagram above.) Then, depending on how you touch the object, the detected capacitance will change, allowing ESP to recognize the different touches or grasps. Specifically, this system is good at detecting how much close contact there is between you and the object, e.g. distinguishing a one finger touch from a full hand grasp. You can also connect use one of your hands as the touch-sensitive object, and then detect how it touches your other hand.

If you use a highly conductive object like metal, you may want to add a thin insulating layer between the object and your hands. For less conductive objects like water or organic material, you should be able to touch the objects directly.

See the [Touché paper (PDF)](https://s3-us-west-1.amazonaws.com/disneyresearch/wp-content/uploads/20140805145650/touchechi20121.pdf) for more details on potential applications.