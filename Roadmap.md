## ~~Basic Functionality for Full Training and Prediction Workflow~~

* ~~Show prediction probabilities for each class.~~
* ~~Multiple training data samples per class.~~
* ~~Way to save and load training data.~~
* ~~Post-processing modules.~~
* ~~Navigating between, deleting, naming, and trimming training samples.~~
* ~~Relabel training samples.~~
* ~~Highlight predictions in the live input data stream.~~

## Example Application Development and Pilot User Testing

* Develop a few reasonable example applications.
* Fix any obvious bugs that crop up in the process.
* Publish our system and examples somewhere for people to download (w/ instructions?)

## Pilot User Testing

* Try the system with a few people and collect feedback 
* 5 people w/ the three of us present, asking people to modify one of our examples
* Example applications (e.g. video game controller). Generate mock keyboard events as control commands.
* Using our laptops? Or making people install Xcode?
* Arduino boards + sensors: 
* We don't support regression yet, so pick example applications appropriately.
* Target the week of March 7 to 11th.
* Need to explain what machine learning is, at a high level.
* Questions to ask: do you think this worked as well for you as for the author of this example? 
* What would make people look at the code and how do they know what's possible to change? Do we want a task that forces people to change the code (e.g. change the classifier)? What about a task that offers people multiple examples and asks them to figure out which one to use? 
* How do we help people know what to tune in the code and how to do it? (Since we don't have parameter tuning in the GUI.)
* Maybe one task where user replicates / rebuilds example. Another where they have to create an application by first choosing from different examples.
* Need feedback on how to help people modify examples, not just on how the UI works. 


## Example Sharing and Calibration

* Way to specify calibration samples to be collected by example user.
* Way to specify desirable qualities of data collected in calibration samples.
* Way to tune post-processing parameters in GUI and visualize results.

## Evaluation / Testing

* Validating model itself: Scoring pipeline and training data using K-folds validation.
* End-to-end testing: Way for user to collect test data to compare with training data provided by example author (in cases where training data is shared). For instance, may want a long time series w/ multiple different classes. Then the GUI can show the classes identified by the pipeline for verification by the user.

## Pipeline Tuning

* Way to tune pre-processing or classifier parameters in GUI.
* Scoring test data across multiple pipeline configurations.

## Integration Into Larger Interactive Project
* Continue port of GRT to Arduino boards.
* Means of streaming predictions from our software back to an Arduino.
* Explore alternative frameworks / setups (e.g. streaming predictions from computer to Arduino or other programs, C++ program running on a Raspberry Pi, etc).

## Refinements (i.e. things we're punting for the initial prototype)
* Need to consider temporal normalization not just values.
* Variable numbers of classes.
* Ability to display arbitrary samples (from the same or different classes) side-by-side.
* Relabeling samples.
* Means of packaging up code and data into a single file.