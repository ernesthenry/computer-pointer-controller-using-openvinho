# Computer Pointer Controller

| Details            |              |
|-----------------------|---------------|
| Programming Language: |  Python 3.6+ |
| Intel OpenVINO ToolKit: | 2020.2.120 |
| Hardware Used: | Intel(R) Core(TM) i7-8750H CPU @ 2.20GHz |
| Device: | CPU |

In this project, I used an Intel® OpenVINO [Gaze Detection model](https://docs.openvinotoolkit.org/latest/_models_intel_gaze_estimation_adas_0002_description_gaze_estimation_adas_0002.html) to control the mouse pointer of my computer. Using the Gaze Estimation model to estimate the gaze of the user's eyes and change the mouse pointer position accordingly. This project demonstrates the ability of running multiple models in the same machine and coordinate the flow of data between those models.

## How It Works
Used the Inference Engine API from Intel's OpenVino ToolKit to build the project.

The gaze estimation model used requires three inputs:

- The head pose
- The left eye image
- The right eye image.

To get these inputs, use the three other OpenVino models below:

- [Face Detection](https://docs.openvinotoolkit.org/latest/_models_intel_face_detection_adas_binary_0001_description_face_detection_adas_binary_0001.html)

- [Facial Landmarks Detection](https://docs.openvinotoolkit.org/latest/_models_intel_landmarks_regression_retail_0009_description_landmarks_regression_retail_0009.html)

- [Head Pose Estimation](https://docs.openvinotoolkit.org/latest/_models_intel_head_pose_estimation_adas_0001_description_head_pose_estimation_adas_0001.html)

- [Gaze Estimation](https://docs.openvinotoolkit.org/latest/_models_intel_gaze_estimation_adas_0002_description_gaze_estimation_adas_0002.html)

### Project Pipeline
Coordinate the flow of data from the input, and then amongst the different models and finally to the mouse controller. The flow of data looks like this:

![image](https://user-images.githubusercontent.com/7910856/87787550-1db1b580-c83c-11ea-9f21-5048c803bf5c.png)

## Project Set Up and Installation

### Directory Structure
```bash
.
├── LICENSE
├── main.py
├── models
│   ├── face-detection-adas-binary-0001.bin
│   ├── face-detection-adas-binary-0001.xml
│   ├── gaze-estimation-adas-0002.bin
│   ├── gaze-estimation-adas-0002.xml
│   ├── head-pose-estimation-adas-0001.bin
│   ├── head-pose-estimation-adas-0001.xml
│   ├── landmarks-regression-retail-0009.bin
│   └── landmarks-regression-retail-0009.xml
├── README.md
├── requirements.txt
├── resources
└── src
    ├── __init__.py
    ├── input_feeder.py
    ├── model.py
    └── mouse_controller.py
```

### Setup and Installation

1. **Install Intel OpenVINO Toolkit**
   Download and install [Intel OpenVINO Toolkit](https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit.html)

2. **Install Dependencies**
   After cloning the repo, install the dependencies:
   ```bash
   pip3 install -r requirements.txt
   ```

3. **Download Models**
   The models are located in `./models/`. If you need to download them:
   ```bash
   python /opt/intel/openvino/deployment_tools/open_model_zoo/tools/downloader/downloader.py \
       --name face-detection-adas-binary-0001
   ```

#### Models Used
- [Face Detection Model](https://docs.openvinotoolkit.org/latest/_models_intel_face_detection_adas_binary_0001_description_face_detection_adas_binary_0001.html)
- [Facial Landmarks Detection Model](https://docs.openvinotoolkit.org/latest/_models_intel_landmarks_regression_retail_0009_description_landmarks_regression_retail_0009.html)
- [Head Pose Estimation Model](https://docs.openvinotoolkit.org/latest/_models_intel_head_pose_estimation_adas_0001_description_head_pose_estimation_adas_0001.html)
- [Gaze Estimation Model](https://docs.openvinotoolkit.org/latest/_models_intel_gaze_estimation_adas_0002_description_gaze_estimation_adas_0002.html)

## Application Usage

```bash
usage: main.py [-h] -fm FACE_MODEL -hp HEAD_POSE_MODEL -fl
               FACIAL_LANDMARKS_MODEL -gm GAZE_MODEL [-d DEVICE]
               [-pt PROB_THRESHOLD] -i INPUT [--out] [-mp [{high,low,medium}]]
               [-ms [{fast,slow,medium}]] [--enable-mouse] [--show-bbox]
               [--debug] [--stats]

optional arguments:
  -h, --help            show this help message and exit
  -fm FACE_MODEL, --face-model FACE_MODEL
                        Path to an xml file with a trained model.
  -hp HEAD_POSE_MODEL, --head-pose-model HEAD_POSE_MODEL
                        Path to an IR model representative for head-pose-model
  -fl FACIAL_LANDMARKS_MODEL, --facial-landmarks-model FACIAL_LANDMARKS_MODEL
                        Path to an IR model representative for facial-
                        landmarks-model
  -gm GAZE_MODEL, --gaze-model GAZE_MODEL
                        Path to an IR model representative for gaze-model
  -d DEVICE, --device DEVICE
                        Specify the target device to infer on: CPU, GPU, FPGA
                        or MYRIAD is acceptable. (Default: CPU)
  -pt PROB_THRESHOLD, --prob_threshold PROB_THRESHOLD
                        Probability threshold for detections
                        filtering(Default: 0.8)
  -i INPUT, --input INPUT
                        Path to image, video file or 'cam' for Webcam.
  --out                 Write video to file.
  -mp [{high,low,medium}], --mouse-precision [{high,low,medium}]
                        The precision for mouse movement (Default: low)
  -ms [{fast,slow,medium}], --mouse-speed [{fast,slow,medium}]
                        The speed for mouse movement (Default: fast)
  --enable-mouse        Enable Mouse Movement
  --show-bbox           Show bounding box and stats on screen [debugging].
  --debug               Show output on screen [debugging].
  --stats               Verbose OpenVINO layer performance stats [debugging].
```

### Usage Example

```bash
source /opt/intel/openvino/bin/setupvars.sh
python main.py \
    --face-model models/face-detection-adas-binary-0001 \
    --head-pose-model models/head-pose-estimation-adas-0001 \
    --facial-landmarks-model models/landmarks-regression-retail-0009 \
    --gaze-model models/gaze-estimation-adas-0002 \
    --input resources/demo.mp4 \
    --debug \
    --show-bbox \
    --enable-mouse \
    --mouse-precision low \
    --mouse-speed fast
```

### Packaging the Application
Use the [Deployment Manager](https://docs.openvinotoolkit.org/latest/_docs_install_guides_deployment_manager_tool.html) to create a runtime package:

```bash
DEVICE='cpu' # or gpu, vpu, gna, hddl
python /opt/intel/openvino/deployment_tools/tools/deployment_manager/deployment_manager.py \
  --targets ${DEVICE} \
  --user_data . \
  --output_dir . \
  --archive_name computer_pointer_controller_${DEVICE}
```

## OpenVino API for Layer Analysis
Query performance measures per layer:

```bash
source /opt/intel/openvino/bin/setupvars.sh
python main.py \
    --face-model models/face-detection-adas-binary-0001 \
    --head-pose-model models/head-pose-estimation-adas-0001 \
    --facial-landmarks-model models/landmarks-regression-retail-0009 \
    --gaze-model models/gaze-estimation-adas-0002 \
    --input resources/demo.mp4 \
    --stats
```

## Edge Cases
- **Multiple People Scenario**: If multiple people are detected in the video frame, the system will use the first detected face
- **No Face Detection**: The system will skip the frame and inform the user

## Future Improvements
- Benchmark the application on various devices to ensure optimum performance
- Profile the application to locate any bottlenecks
- Improve gaze estimation coordinate calculations for better accuracy
- Add HSV-based pre-processing to minimize errors due to lighting conditions

## Technical Implementation

### Core Components
- **Face Detection**: Detects faces in the input frame
- **Facial Landmarks**: Identifies key facial points for eye region extraction
- **Head Pose Estimation**: Determines head orientation angles
- **Gaze Estimation**: Calculates gaze direction using eye images and head pose
- **Mouse Controller**: Translates gaze coordinates to mouse movements

### Performance Features
- Real-time processing capability
- Multiple hardware device support (CPU, GPU, FPGA, MYRIAD)
- Configurable precision and speed settings
- Debug visualization options


**Author:** Ernest Henry
