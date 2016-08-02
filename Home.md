![ESP Screenshot](https://cloud.githubusercontent.com/assets/405058/17263390/b2aff8cc-5595-11e6-9886-60e92ed0dc22.png)

# Overview

ESP (Example-based Sensor Prediction) system leverages expert examples to support users in applying machine learning to a wide range of real-time sensor-based applications. Machine learning pipelines are specified in code using the [Gesture Recognition Toolkit](http://nickgillian.com/grt/). This code generates a user-interface for iteratively collecting and refining training data and tuning the pipeline for particular projects. (We use [openFrameworks](http://openframeworks.cc) to render the interface.)

You can learn more about the project from the [Arduino blog post](https://blog.arduino.cc/2016/04/27/machine-learning-for-the-maker-community/) or [the talk](https://youtu.be/Cby64bjbYxE). We've also written up many of the [[considerations]] involved in building this kind of system.

# Applications

We've built some applications to demonstrate the possibilities of the ESP system:
* [gesture recognition using an accelerometer](https://create.arduino.cc/projecthub/mellis/gesture-recognition-using-accelerometer-and-esp-mac-only-71faa1)
* speaker identification, i.e. using a microphone to tell who is talking
* color recognition, e.g. for recognizing different objects based on their color
* a [Touché-like example](https://github.com/damellis/ESP/wiki/%5BExample%5D-Touché-swept-frequency-capacitive-sensing) for detecting the way someone is touching or holding an object
* walk detection using an accelerometer

We've also written up some [[notes on other possible applications | Applications]].

# Input and Output

ESP supports a variety of input and output streams, including Arduino boards reading from sensors, TCP connections, and laptop microphone.

# Installation Instructions

For installation instructions, see the main [README](https://github.com/damellis/ESP).

Also, check out the [API documentation](http://damellis.github.io/ESP/)