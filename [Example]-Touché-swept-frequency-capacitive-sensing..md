# Overview

This example uses swept-frequency capacitive sensing to identify how someone is grasping an object or touching a surface. It's a version of the [Touché project](https://www.disneyresearch.com/project/touche-touch-and-gesture-sensing-for-the-real-world/) by Ivan Poupyrev et al. We're using an [Arduino circuit by DZL](http://dzlsevilgeniuslair.blogspot.se/2012/05/arduino-do-touche-dance.html) and started from [code by Mads Hobye](http://www.instructables.com/id/Touche-for-Arduino-Advanced-touch-sensing/?ALLSTEPS). 

# Circuit

We're using the following circuit. The labeling of the Arduino pins is a little confusing. The 10K resistor at the top is connected to digital pin 9 of the Arduino (labeled as pin 22 in the diagram); the 1M resistor is connected to analog input pin 0 (A0) (pin 7 in the diagram).

![Touché circuit.](https://cloud.githubusercontent.com/assets/405058/17348588/ff6d94f6-58cb-11e6-9ad5-e218bba4c5ab.jpg)

Components: [100 pF capacitor](https://www.digikey.com/short/3mz374), [10 nF (10,000 pF) capacitor](https://www.digikey.com/short/3mz3t7), [10 mH inductor](https://www.digikey.com/short/3mz3t9), [1N4148 diode](https://www.digikey.com/short/3mz3tr), 10K resistor, 3.3K resistor, 1M resistor.