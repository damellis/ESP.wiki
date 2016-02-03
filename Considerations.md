# Getting Good Signals

If you're not getting good data out of your sensors in the first place, nothing else is going to do any good. This includes:
* correct hookup / functioning sensors / etc.
* lowering noise (and knowing what's "good enough")
* testing response of sensor data to physical phenomenon (calibration)

For example, how do you calibrate a microphone? Can't necessarily ensure silence, nor know the exact volume reaching the microphone. Could try cross comparison with the microphone on the computer, but is the volume the same on both microphones? What about other characteristics (frequency response, etc)?

# Managing Training Data

This includes acquiring, labeling, and editing training samples. It could also include drawing on existing corpuses of data, or allowing users to share data with each other.

# Configuring Pipeline

Includes pre-processing, feature selection, classifier selection & tuning, etc.

e.g. speed vs. accuracy  
false positive vs. false negative  

Marking up example so that we know which parameters people should be able to tweak and what they do.

What about cases where there's no machine learning algorithm? Just signal processing. There might still be some interesting things to do.

# Evaluation / Testing

How do I know if it's working? How do I know what's not working?