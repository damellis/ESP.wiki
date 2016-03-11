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

## Example Sharing and Calibration

* Way to specify calibration samples to be collected by example user.
* Way to specify desirable qualities of data collected in evaluation samples.
* Naming individual features.

## Evaluation / Testing

* End-to-end testing: Way for user to collect test data to compare with training data provided by example author (in cases where training data is shared). For instance, may want a long time series w/ multiple different classes. Then the GUI can show the classes identified by the pipeline for verification by the user.
* Way to specify ground truth in test data so we can compute accuracy and recall.
* Save all live data history for use as potential training or test data.
* Way to create new training samples from history of live data (or from test data).
* Validating model itself: Scoring pipeline and training data using K-folds validation.

## Documentation
* Documentation of the GUI: keyboard shortcuts, etc.

## Pipeline Tuning

* Way to tune post-processing parameters in GUI and visualize results.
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