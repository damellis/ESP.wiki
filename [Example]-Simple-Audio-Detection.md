In this example, we will show you how to use [ESP](https://github.com/damellis/ESP) to create a simple audio classifier that can recognize sounds with distinct frequency spectrum characteristics.

The source code of this example can be found in the repository [[link](https://github.com/damellis/ESP/blob/master/Xcode/ESP/src/user_audio_beat.h)].

## Video & Screenshots

Here is a short [video](https://youtu.be/2df49fEzFUw) of demonstrating piano key press detection.

![Calibration](https://cloud.githubusercontent.com/assets/941519/15068071/a0e18aec-1329-11e6-9970-47da0e648da4.png)
![Pipeline and FFT](https://cloud.githubusercontent.com/assets/941519/15068072/a0f32928-1329-11e6-9577-f0a86b6836d8.png)
![Training data with FFT features](https://cloud.githubusercontent.com/assets/941519/15068073/a0fc2a32-1329-11e6-8262-43fc18e0cd3f.png)

## What you will need?

A Macbook with ESP setup (see the installation guide from the [README](https://github.com/damellis/ESP/blob/master/README.md). We will use the Macbook built-in microphone for this example. Optionally, you can plug in an external microphone.

The example can also be configured to use an [electret microphone](https://en.wikipedia.org/wiki/Electret_microphone) hooked up to an Adruino. You should program the Arduino with this [code](https://github.com/damellis/ESP/blob/master/Arduino/ElectretMicrophone/ElectretMicrophone.ino). Also update the input stream ([line 4](https://github.com/damellis/ESP/blob/master/Xcode/ESP/src/user_audio_beat.h#L4)) with [SerialStream](http://damellis.github.io/ESP/class_serial_stream.html).

## Background knowledge

### FFT

Fast Fourier Transform (FFT) is a signal processing technique to convert a
signal from its original domain (such as time) to a representation in the
frequency domain.

### SVM

Support Vector Machines (SVM) a discriminative classifier formally defined by a
separating hyperplane. The discriminative nature makes it a nice fit for audio
classification. For more about SVM, please see the
[OpenCV SVM tutorial](http://docs.opencv.org/2.4/doc/tutorials/ml/introduction_to_svm/introduction_to_svm.html).

## Example code walkthrough

```c++
void setup() {
    stream.setLabelsForAllDimensions({"audio"});

    pipeline.addFeatureExtractionModule(
        FFT(kFFT_WindowSize, kFFT_HopSize,
            DIM, FFT::RECTANGULAR_WINDOW, true, false));

    pipeline.setClassifier(
        SVM(SVM::LINEAR_KERNEL, SVM::C_SVC, true, true));

    pipeline.addPostProcessingModule(ClassLabelFilter(25, 40));

    calibrator.addCalibrateProcess("Bias", "Remain silent", backgroundCollected)
              .addCalibrateProcess("Range", "Shout as much as possible", shoutCollected);

    useInputStream(stream);
    useCalibrator(calibrator);
    usePipeline(pipeline);
}
```

## Future work and ideas

One possible idea is to use this pipeline to detect customized tangible input
devices such as Lamello [1].

[1] Savage, Valkyrie, et al. "Lamello: Passive acoustic sensing for tangible
input components." Proceedings of the 33rd Annual ACM Conference on Human
Factors in Computing Systems. ACM, 2015.
