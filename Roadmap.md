# This page is obsolete. See: https://github.com/damellis/sensors/milestones

## ~~Basic Functionality for Full Training and Prediction Workflow~~

* ~~Show prediction probabilities for each class.~~
* ~~Multiple training data samples per class.~~
* ~~Way to save and load training data.~~
* ~~Post-processing modules.~~
* ~~Navigating between, deleting, naming, and trimming training samples.~~
* ~~Relabel training samples.~~
* ~~Highlight predictions in the live input data stream.~~

## Example Application Development

* ~~Develop a few reasonable example applications.~~
* ~~Fix any obvious bugs that crop up in the process.~~
* [Auto trim background / resting data in DTW example?](https://github.com/damellis/sensors/issues/96)
* ~~Develop a good / reliable audio classification example.~~

## Example Sharing and Calibration

* ~~Way to specify calibration samples to be collected by example user and use those samples to calibrate incoming sensor data. Calibration may need to transform training (and test) data as well as live data.~~
* [Way to specify desirable qualities of data collected in evaluation samples / provide warnings or errors if samples aren't good.](https://github.com/damellis/sensors/issues/138)

## Pipeline Tuning

* ~~Way to tune post-processing parameters in GUI and visualize results.~~
* ~~Way to tune pre-processing or classifier parameters in GUI, especially null rejection thresholds.~~

## Evaluation / Testing

* ~~End-to-end testing: Way for user to collect test data to compare with training data provided by example author (in cases where training data is shared). For instance, may want a long time series w/ multiple different classes. Then the GUI can show the classes identified by the pipeline for verification by the user.~~
* [Way to save and load test data.](https://github.com/damellis/sensors/issues/69)

## Training Data

* [Way to create new training samples from history of live data (or from test data).](https://github.com/damellis/sensors/issues/87)
* [Way to create test data from history of live data.](https://github.com/damellis/sensors/issues/87)

## Usability Improvements

* ~~Run even if OStreams can't connect.~~
* ~~Keyboard shortcut for saving current training data.~~
* ~~Visual indication that training data has changed since model was last trained.~~
* [Visual indication that training is complete.](https://github.com/damellis/sensors/issues/79)
* ~~Draw outlines on tabs.~~

## Documentation
* [Documentation of the GUI: keyboard shortcuts, etc.](https://github.com/damellis/sensors/issues/137)

# Later (i.e. post user-study / UIST deadline)

## Naming Individual Features / Dimensions / Samples

* ~~[Labeling individual dimensions of sensor data.](https://github.com/damellis/sensors/issues/83)~~
* [Labeling individual features.](https://github.com/damellis/sensors/issues/84)

## Output Streams
* [Means of streaming predictions from our software back to an Arduino.](https://github.com/damellis/sensors/issues/63)
* [Means of calling user function with predictions.](https://github.com/damellis/sensors/issues/64)

## Input Streams
* [Kinect as input data stream.](https://github.com/damellis/sensors/issues/81)

## Porting
* [Continue port of GRT to Arduino boards.](https://github.com/damellis/sensors/issues/139)
* [Explore running on the Raspberry Pi (using its I/O directly).](https://github.com/damellis/sensors/issues/140)

## Training Data
* [Variable numbers of classes.](https://github.com/damellis/sensors/issues/141)
* [Ability to display arbitrary samples (from the same or different classes) side-by-side.](https://github.com/damellis/sensors/issues/142)
* [Ability to name individual training samples.](https://github.com/damellis/sensors/issues/143)

## Evaluation / Testing

* [Scoring test data across multiple pipeline configurations.](https://github.com/damellis/sensors/issues/151)
* [Way to specify ground truth in test data so we can compute accuracy and recall.](https://github.com/damellis/sensors/issues/144)
* [Validating model itself: Scoring pipeline and training data using K-folds validation.](https://github.com/damellis/sensors/issues/116)
* [Ability to compare different training data sets (e.g. in different tabs).](https://github.com/damellis/sensors/issues/147)

## Other
* [Timestamping sensor data and temporal normalization.](https://github.com/damellis/sensors/issues/148)
* ~~Relabeling samples.~~
* ~~Means of packaging up code and data into a single file.~~

# Future

* [Support multiple independent models.](https://github.com/damellis/sensors/issues/149)