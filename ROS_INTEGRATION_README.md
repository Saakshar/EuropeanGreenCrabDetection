# ROS Integration Guide for EGC Detector

This guide provides step-by-step instructions to connect the Emerald Green Crab (EGC) Detector to ROS2, enabling it to receive images through ROS and output annotated images with bounding boxes.

## Overview

The detector will:
- **Subscribe** to `/camera/image_raw` (input images from camera/simulator)
- **Process** images with YOLOv8 detection
- **Publish** to `/egc/image_annotated` (output images with bounding boxes)
- **Publish** to `/egc/detections_json` (detection metadata as JSON)

## Prerequisites

### Step 1: Install ROS2

Choose your platform and follow the official installation:

#### **Windows**
```powershell
# Using Chocolatey (recommended)
choco install ros2-jazzy

# Verify installation
ros2 --version
```

Or download from: https://docs.ros.org/en/humble/Installation/Windows-Install-Binary.html

#### **Linux (Ubuntu 22.04 or 24.04)**
```bash
# Add ROS2 repository
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install ROS2 Humble (or Jazzy)
sudo apt-get update
sudo apt-get install ros-humble-desktop

# Verify
ros2 --version
```

#### **macOS**
Follow: https://docs.ros.org/en/humble/Installation/macOS-Install-Binary.html

---

## Step 2: Install Dependencies

### Python Packages

```bash
# Activate correct Python version for ROS2
# Humble: Python 3.11
# Jazzy: Python 3.13

# Install required packages
pip install ultralytics opencv-python numpy

# Install ROS2 Python tools
pip install cv-bridge

# (Optional) For advanced detection features
pip install vision-msgs
```

### System Packages (Linux Only)

```bash
# ROS2 sensor and standard message types
sudo apt-get install \
  ros-humble-sensor-msgs \
  ros-humble-std-msgs \
  ros-humble-cv-bridge
```

---

## Step 3: Set Up Your Environment

### Windows

Create a batch file to source ROS2 setup (e.g., `setup_ros2.bat`):

```batch
@echo off
:: Adjust path to your ROS2 installation
call C:\dev\ros2_jazzy\setup.bat
cmd /k
```

Or in PowerShell:
```powershell
& "C:\dev\ros2_jazzy\setup.ps1"
```

### Linux/macOS

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
source /opt/ros/humble/setup.bash
# or for Jazzy:
# source /opt/ros/jazzy/setup.bash
```

Then reload:
```bash
source ~/.bashrc
```

---

## Step 4: Run the Detector with ROS2

You have two options to get started:

### **Option A: Using ROS2 Launch (Recommended)**

```bash
# Source ROS2 environment first
source /opt/ros/humble/setup.bash  # or your ROS2 version

# Navigate to project directory
cd /path/to/MATEROV-AI_Imaging

# Launch the detector
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py
```

### **Option B: Direct Python Execution**

```bash
# Source ROS2 environment
source /opt/ros/humble/setup.bash

# Run detector
python green_crab_ws/src/GroundingDINO/green_crab_only.py ros2 \
    --input-topic /camera/image_raw \
    --output-topic /egc/image_annotated \
    --detections-topic /egc/detections_json \
    --conf 0.35 \
    --iou 0.45 \
    --publish-vision-msgs
```

**Parameters:**
- `--input-topic`: ROS2 topic to subscribe to for input images
- `--output-topic`: ROS2 topic to publish annotated images
- `--detections-topic`: ROS2 topic to publish detection metadata (JSON format)
- `--conf`: Detection confidence threshold (0.0-1.0, default 0.35)
- `--iou`: IOU threshold for non-maximum suppression (default 0.45)
- `--publish-vision-msgs`: Enable publishing standardized Detection2DArray messages

---

## Step 5: Monitor ROS2 Topics

In **another terminal** (with ROS2 sourced):

### View Available Topics

```bash
ros2 topic list
```

You should see:
```
/camera/image_raw          (input)
/egc/image_annotated       (output)
/egc/detections_json       (output)
/egc/detections_2d         (output, if vision_msgs enabled)
```

### View Detection Output

```bash
# Watch JSON detections in real-time
ros2 topic echo /egc/detections_json
```

Example output:
```json
{
  "frame_id": "camera",
  "stamp_sec": 1711464000,
  "stamp_nanosec": 123456789,
  "count": 2,
  "detections": [
    {
      "label": "green_crab",
      "class_id": 0,
      "confidence": 0.954,
      "x1": 100,
      "y1": 150,
      "x2": 250,
      "y2": 350
    },
    {
      "label": "green_crab",
      "class_id": 0,
      "confidence": 0.832,
      "x1": 400,
      "y1": 200,
      "x2": 500,
      "y2": 380
    }
  ]
}
```

### Monitor Image Frame Rate

```bash
# Check how many frames per second are being processed
ros2 topic hz /egc/image_annotated
```

### View Image With Bounding Boxes

```bash
# Install ROS2 image viewer (Linux/macOS)
sudo apt-get install ros-humble-rqt-image-view

# Run image viewer
rqt_image_view

# Then select /egc/image_annotated in the dropdown
```

---

## Step 6: Connect Your Camera or Image Source

The detector listens to `/camera/image_raw`. You need to provide images through this topic:

### Option A: Physical Camera (USB/ROS Camera Driver)

```bash
# Install camera driver for ROS2
sudo apt-get install ros-humble-usb-cam

# Launch camera driver
ros2 launch usb_cam camera.launch.py
```

Verify camera is publishing:
```bash
ros2 topic list | grep camera
ros2 topic echo /camera/image_raw
```

### Option B: Simulated Camera (For Testing)

Create a test image publisher script (e.g., `test_camera_publisher.py`):

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
import cv2
from cv_bridge import CvBridge
import time

class TestCameraPublisher(Node):
    def __init__(self):
        super().__init__('test_camera_publisher')
        self.publisher = self.create_publisher(Image, '/camera/image_raw', 10)
        self.bridge = CvBridge()
        
        # Load test image (use any image file)
        self.image = cv2.imread('path/to/test_image.jpg')
        
        self.timer = self.create_timer(0.1, self.publish_image)  # 10 Hz
        self.get_logger().info('Publishing test images at 10 Hz')
    
    def publish_image(self):
        msg = self.bridge.cv2_to_imgmsg(self.image, encoding='bgr8')
        self.publisher.publish(msg)

def main():
    rclpy.init()
    node = TestCameraPublisher()
    rclpy.spin(node)

if __name__ == '__main__':
    main()
```

Run it:
```bash
python test_camera_publisher.py
```

### Option C: ROS2 Bag File (Recorded Data)

If you have recorded ROS2 data:

```bash
# Play back recorded images
ros2 bag play path/to/recorded_data/
```

---

## Step 7: View Results

### Real-Time Monitoring Terminal Setup

Open 3-4 terminals side by side:

**Terminal 1: Source ROS2 & Launch Detector**
```bash
source /opt/ros/humble/setup.bash
cd /path/to/MATEROV-AI_Imaging
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py
```

**Terminal 2: Launch Camera Driver (if using physical camera)**
```bash
source /opt/ros/humble/setup.bash
ros2 launch usb_cam camera.launch.py
```

**Terminal 3: View Detections**
```bash
source /opt/ros/humble/setup.bash
ros2 topic echo /egc/detections_json
```

**Terminal 4: View Image With Boxes (optional but recommended)**
```bash
source /opt/ros/humble/setup.bash
rqt_image_view
# Select /egc/image_annotated in the UI
```

---

## Configuration

### Adjust Detection Settings

Edit `green_crab_ws/src/GroundingDINO/ros2/config/egc_ros2_profile.yaml`:

```yaml
detector:
  python_executable: python3
  script_path: ../green_crab_only.py
  
  # Model thresholds
  conf: 0.35        # Lower = more detections (higher recall)
  iou: 0.45         # Lower = fewer merged boxes
  
  # ROS2 topics
  input_topic: /camera/image_raw
  output_topic: /egc/image_annotated
  detections_topic: /egc/detections_json
  detections2d_topic: /egc/detections_2d
  
  queue_size: 10
  publish_vision_msgs: true
```

Then launch with custom config:
```bash
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py \
    profile:=/path/to/custom/profile.yaml
```

---

## Troubleshooting

### Issue: Detector Won't Start - "No module named 'rclpy'"

**Cause**: ROS2 Python bindings not available

**Solution**:
```bash
# Verify ROS2 is properly installed and sourced
ros2 --version

# Reinstall cv_bridge
pip install --force-reinstall --no-cache-dir cv-bridge

# Try verification script
python green_crab_ws/src/GroundingDINO/verify_ros2_compatibility.py
```

### Issue: No Images Received on `/camera/image_raw`

**Solution**:
```bash
# Check if camera topic exists
ros2 topic list | grep camera

# If not, launch a camera driver or test publisher
python test_camera_publisher.py

# Verify data is being published
ros2 topic echo /camera/image_raw | head -20
```

### Issue: Detector Runs But No Output on `/egc/image_annotated`

**Cause**: Detector may be waiting for images or there's an error

**Solution**:
1. Check detector logs in Terminal 1 - look for error messages
2. Verify ROS2 master is running: `ros2 daemon status`
3. Restart ROS2 daemon: `ros2 daemon kill && ros2 daemon start`
4. Check topics are connected: `ros2 topic list`

### Issue: No Detections (Confidence Too High)

**Solution**: Lower the confidence threshold

**In Terminal 1** (stop detector with Ctrl+C), re-launch with:
```bash
python green_crab_ws/src/GroundingDINO/green_crab_only.py ros2 --conf 0.15
```

---

## Output Topics Reference

### `/camera/image_raw` (Input - Subscribe)

- **Type**: `sensor_msgs/Image`
- **Encoding**: BGR8 or RGB8
- **Purpose**: RAW camera images from camera driver

### `/egc/image_annotated` (Output - Publish)

- **Type**: `sensor_msgs/Image`
- **Encoding**: BGR8
- **Purpose**: Original image with green bounding boxes drawn
- **Format**: Same resolution as input, with detection boxes overlaid

### `/egc/detections_json` (Output - Publish)

- **Type**: `std_msgs/String`
- **Purpose**: Detection metadata in JSON format
- **Content**: 
  - `frame_id`: ROS frame identifier
  - `stamp_sec` & `stamp_nanosec`: Image timestamp
  - `count`: Number of detections
  - `detections`: Array of detected objects with:
    - `label`: Object class (e.g., "green_crab")
    - `class_id`: Numeric class identifier
    - `confidence`: Detection confidence (0.0-1.0)
    - `x1, y1, x2, y2`: Bounding box coordinates (pixels)

### `/egc/detections_2d` (Output - Publish, Optional)

- **Type**: `vision_msgs/Detection2DArray`
- **Purpose**: Standardized detection format for ROS2 vision pipeline
- **Requires**: `vision_msgs` package
- **Note**: Enable with `--publish-vision-msgs` flag

---

## Next Steps

### For Real Deployment

1. **Test with your camera**: Connect actual camera and verify detections
2. **Tune confidence threshold**: Adjust `--conf` for your use case
3. **Record ROS2 bag**: Capture test data for analysis
   ```bash
   ros2 bag record /egc/detections_json /egc/image_annotated -o test_run
   ```
4. **Integrate with downstream**: Connect detector output to your application

### For Advanced Users

1. **Create custom launch file**: `roslaunch` with specific environmental variables
2. **ROS2 parameters**: Use ROS2 parameter server for dynamic configuration
3. **ROS2 services**: Create detection request/response service (not streaming)
4. **Docker container**: Containerize detector with ROS2 for portability

---

## Quick Command Reference

```bash
# Initialize ROS2 environment (do this in every new terminal)
source /opt/ros/humble/setup.bash

# Start detector
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py

# List all topics
ros2 topic list

# View topic content
ros2 topic echo /egc/detections_json

# Monitor message rate
ros2 topic hz /egc/image_annotated

# View image topics with GUI
rqt_image_view

# Check system health
ros2 doctor

# Kill ROS2 daemon (if stuck)
ros2 daemon kill
```

---

## Additional Resources

- **[ROS2 Official Documentation](https://docs.ros.org/)** - Complete ROS2 reference
- **[Full Compatibility Guide](./green_crab_ws/ROS2_COMPATIBILITY.md)** - Detailed configuration
- **[Windows Setup Guide](./green_crab_ws/ros2/ROS2_WINDOWS_SETUP.md)** - Windows-specific instructions
- **[Compatibility Checker](./green_crab_ws/src/GroundingDINO/verify_ros2_compatibility.py)** - Auto-verify setup

---

## Support

If you encounter issues:

1. Run the compatibility checker:
   ```bash
   python green_crab_ws/src/GroundingDINO/verify_ros2_compatibility.py
   ```

2. Check the error message - detector provides helpful setup guidance

3. Review troubleshooting section above

4. Consult full documentation files in the project

---

**Last Updated**: March 26, 2026  
**Tested With**: ROS2 Humble & Jazzy, Python 3.11/3.13, Windows 11, Ubuntu 22.04/24.04  
**Status**: ✅ Production Ready
