# User Workflow

1. Download example, which includes:
    * Arduino code
    * pipeline configuration (as C++ code or a serialized file)
    * training data
    * test data
    * additional information, e.g. for calibration of sensors
1. Run example code:
    * Build circuit / connect sensors
    * Upload Arduino code to Arduino
    * Launch the GUI
1. Work with the GUI:
    * Calibrate sensors
    * View real-time data and predictions (based on bundled training data)
    * Record additional training data (to existing or new classes)
    * Record test data (for evaluation with the user's physical setup)
    * Make tweaks to pipeline and evaluate against bundled or custom test data
1. Develop larger project:
    * Add to circuit
    * Modify Arduino code

![User Workflow](https://drive.google.com/file/d/0Bwv_OUxSyfU1ODduMWNCMGxyRzA/view?usp=sharing)

# Example Author Workflow