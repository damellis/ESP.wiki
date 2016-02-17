## Basic Functionality for Full Training and Prediction Workflow

* ~~Show prediction probabilities for each class.~~
* ~~Multiple training data samples per class.~~
* ~~Way to save and load training data.~~
* ~~Post-processing modules.~~
* Navigating between, deleting, naming, and trimming training samples.

## Evaluation / Testing

* Scoring pipeline and training data using K-folds validation.
* Way for user to collect test data to compare with training data provided by example author (in cases where training data is shared).

## Example Sharing / Pipeline Tuning
* Way to tune particular pipeline parameters in GUI.
* Scoring test data across multiple pipeline configurations.
* Way to specify calibration samples to be collected by example user.
* Way to specify desirable qualities of data collected in calibration samples.
* Need to consider temporal normalization not just values.

## Integration Into Larger Interactive Project
* Continue port of GRT to Arduino boards.
* Means of streaming predictions from our software back to an Arduino.
* Explore alternative frameworks / setups (e.g. streaming predictions from computer to Arduino or other programs, C++ program running on a Raspberry Pi, etc).

## Refinements (i.e. things we're punting for the initial prototype)
* Temporal normalization.
* Variable numbers of classes.
* Ability to display arbitrary samples (from the same or different classes) side-by-side.
* Relabeling samples.