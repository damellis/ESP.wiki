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

![User Flowchart](https://dl.dropboxusercontent.com/s/zphgn1fc1xhiw8n/userWorkflow02.png?dl=0)

# Example Author Workflow

![Author Flowchart](https://dl.dropboxusercontent.com/s/lrffo1aj0egp3iq/authorWorkflow.png?dl=0)
