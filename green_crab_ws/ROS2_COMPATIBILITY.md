# ROS2 Compatibility Guide - EGC Detector

This guide provides complete information on ensuring the EGC (Emerald Green Crab) detector system is fully compatible with ROS2, with special attention to Windows setup.

## Quick Start

### For Unix/Linux Systems (Recommended)

```bash
# Install ROS2 Humble or Jazzy
sudo apt-get install ros-<distro>-desktop

# Source ROS2 environment
source /opt/ros/<distro>/setup.bash

# Run detector
python green_crab_only.py ros2
```

### For Windows Systems

```powershell
# Source ROS2 environment
call C:\dev\ros2_jazzy\setup.bat

# Verify ROS2 compatibility
python verify_ros2_compatibility.py

# Run detector
python green_crab_only.py ros2
```

## System Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **OS** | Windows 10+ or Linux | WSL2 Ubuntu recommended for Windows |
| **ROS2** | Humble (2022.12) or Jazzy (2024.04) | Jazzy recommended for newer Python versions |
| **Python** | 3.11 (Humble) or 3.13 (Jazzy) | Must match ROS2 requirements |
| **C++ Build Tools** | Required | For building some native packages |
| **RAM** | 4GB minimum | 8GB+ recommended for inference |
| **GPU** | Optional | NVIDIA GPU recommended for faster inference |

## Compatibility Verification

### Run Automatic Compatibility Check

```bash
python verify_ros2_compatibility.py
```

This script checks:
- ✓ Python version compatibility
- ✓ ROS2 environment setup
- ✓ Required Python packages (rclpy, cv_bridge, etc.)
- ✓ Optional packages (vision_msgs)
- ✓ Launch files and bridge utilities

### Manual Installation Verification

```bash
# Check ROS2 version
ros2 --version

# Check rclpy
python -c "import rclpy; print(f'rclpy version: {rclpy.__version__}')"

# Check cv_bridge
python -c "import cv_bridge; print('cv_bridge OK')"

# Check sensor_msgs
python -c "from sensor_msgs.msg import Image; print('sensor_msgs OK')"

# Check vision_msgs (optional)
python -c "from vision_msgs.msg import Detection2D; print('vision_msgs OK')"
```

## Installation Guides

### Platform-Specific Setup

- **[Windows Setup Guide](ros2/ROS2_WINDOWS_SETUP.md)** - Complete Windows installation and troubleshooting
- **[WSL2 Ubuntu Setup](ros2/ROS2_WINDOWS_SETUP.md#wsl2-alternative-recommended)** - Using Windows Subsystem for Linux 2
- **[Linux/Ubuntu Setup](https://docs.ros.org/en/humble/Installation/)** - Standard ROS2 installation (recommended)

### Detailed Installation

For step-by-step instructions, see:
- [Windows Binary Installation](https://docs.ros.org/en/humble/Installation/Windows-Install-Binary.html)
- [Ubuntu Installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [macOS Installation](https://docs.ros.org/en/humble/Installation/macOS-Install-Binary.html)

## Running the Detector with ROS2

### Method 1: Using ROS2 Launch (Recommended)

```bash
# Source ROS2
source /opt/ros/<distro>/setup.bash

# Launch detector
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py

# With custom configuration
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py \
    profile:=/path/to/custom/profile.yaml
```

### Method 2: Direct Python Execution

```bash
source /opt/ros/<distro>/setup.bash
python green_crab_only.py ros2 \
    --conf 0.35 \
    --iou 0.45 \
    --input-topic /camera/image_raw \
    --output-topic /egc/image_annotated \
    --detections-topic /egc/detections_json
```

### Method 3: JSON Bridge (Works Without ROS2 Python Bindings)

Use this method if ROS2 Python bindings (rclpy) are not available:

```bash
# Terminal 1: Run detector (no ROS2 integration)
python green_crab_only.py infer

# Terminal 2: Watch JSON output
python ros2/egc_ros2_json_bridge.py --mode watch

# Terminal 3 (if ROS2 available): Publish to ROS2 topics
python ros2/egc_ros2_json_bridge.py --mode publish
```

## Configuration

### ROS2 Configuration File

Edit `green_crab_ws/src/GroundingDINO/ros2/config/egc_ros2_profile.yaml`:

```yaml
detector:
  # Python executable (use full path on Windows)
  python_executable: /usr/bin/python3.11  # or C:/path/to/python.exe
  
  # Detector script path
  script_path: ../green_crab_only.py
  
  # Model parameters
  conf: 0.35        # Detection confidence threshold
  iou: 0.45         # IOU threshold for NMS
  
  # ROS2 topics
  input_topic: /camera/image_raw          # Input image topic
  output_topic: /egc/image_annotated      # Annotated image output
  detections_topic: /egc/detections_json  # Detection metadata (JSON)
  detections2d_topic: /egc/detections_2d  # Detection2DArray (if vision_msgs available)
  
  # Message queue
  queue_size: 10
  
  # Optional: publish vision_msgs Detection2DArray
  publish_vision_msgs: true
```

### Adjusting Detection Thresholds

```bash
# Lower confidence threshold = more detections (higher recall, lower precision)
python green_crab_only.py ros2 --conf 0.15

# Higher IOU threshold = fewer overlapping boxes
python green_crab_only.py ros2 --iou 0.65
```

## Monitoring ROS2 Topics

### View Available Topics

```bash
ros2 topic list
```

Expected output:
```
/camera/image_raw
/egc/image_annotated
/egc/detections_json
/egc/detections_2d
```

### Monitor Detection Output

```bash
# Watch detection JSON output
ros2 topic echo /egc/detections_json

# View image rate and topic info
ros2 topic info /egc/image_annotated
ros2 topic hz /egc/image_annotated
```

### Record and Replay Data

```bash
# Record all topics
ros2 bag record -o egc_detection_data /egc/detections_json /egc/image_annotated

# Play back recording
ros2 bag play egc_detection_data
```

## Troubleshooting

### Common Issues and Solutions

#### Issue: "No module named 'rclpy'"

**Cause**: ROS2 Python bindings not available

**Solution**:
1. Verify Python version matches ROS2 requirements
2. Run: `python verify_ros2_compatibility.py`
3. Reinstall cv_bridge: `pip install --force-reinstall --no-cache-dir cv-bridge`
4. Use JSON bridge method as fallback

#### Issue: "cv_bridge.error: [image2mat] Unsupported image encoding"

**Cause**: Image encoding mismatch

**Solution**:
- Ensure camera driver publishes in BGR8 or RGB8 format
- Check: `ros2 topic echo /camera/image_raw | grep encoding`

#### Issue: Vision messages not available

**Cause**: vision_msgs package not installed

**Solution**:
```bash
# Ubuntu
sudo apt-get install ros-<distro>-vision-msgs

# Windows
pip install vision-msgs

# Or run detector without vision_msgs
python green_crab_only.py ros2 --no-publish-vision-msgs
```

#### Issue: Detector crashes during ROS2 initialization

**Solution**:
1. Check ROS2 environment: `echo $ROS_DISTRO` (Linux) or `echo %ROS_DISTRO%` (Windows)
2. Ensure ROS2 setup is sourced in current shell
3. Check ROS2 daemon: `ros2 daemon status`
4. Clear ROS2 cache: `rm -rf ~/.ros/` (Linux) or similar on Windows

### Diagnostics

Make sure to run the compatibility checker:

```bash
python verify_ros2_compatibility.py
```

Or for Windows:

```powershell
python .\verify_ros2_compatibility.py
```

## Topic Specifications

### Input Topic: `/camera/image_raw`

- **Type**: `sensor_msgs/Image`
- **Encoding**: BGR8 or RGB8
- **Format**: ROS2 Image message from camera driver
- **Expected Rate**: 10-30 Hz

### Output Topic: `/egc/image_annotated`

- **Type**: `sensor_msgs/Image`
- **Encoding**: BGR8
- **Content**: Original image with drawn bounding boxes
- **Rate**: Same as input

### Output Topic: `/egc/detections_json`

- **Type**: `std_msgs/String`
- **Content**: JSON-formatted detection metadata
- **Format**:
```json
{
  "frame_id": "camera_link",
  "stamp_sec": 1234567890,
  "stamp_nanosec": 123456789,
  "count": 3,
  "detections": [
    {
      "label": "green_crab",
      "class_id": 0,
      "confidence": 0.95,
      "x1": 100,
      "y1": 150,
      "x2": 200,
      "y2": 250
    }
  ]
}
```

### Output Topic: `/egc/detections_2d`

- **Type**: `vision_msgs/Detection2DArray` (if available)
- **Content**: Standardized detection format compatible with ROS2 vision pipeline
- **Note**: Requires vision_msgs package

## Performance Optimization

### Reducing Latency

1. **Decrease queue size**: `--queue-size 3` instead of 10
2. **Optimize model**: Use lighter model or reduce input resolution
3. **GPU acceleration**: Ensure CUDA available for ultralytics
4. **Thread priority**: Run on dedicated CPU cores

### Monitoring Performance

```bash
# Check message latency
ros2 topic hz /egc/image_annotated

# Monitor system resources
ros2 node info /egc_detector_node

# Check message queue buildup
ros2 topic list --count
```

## Advanced Configuration

### Custom Profile Configuration

Create multiple profiles for different scenarios:

```yaml
# High-speed mode (lower accuracy, faster)
detector:
  python_executable: python3.11
  script_path: ../green_crab_only.py
  conf: 0.5
  iou: 0.6
  queue_size: 5

# High-accuracy mode (slower, more detections)
detector:
  python_executable: python3.11
  script_path: ../green_crab_only.py
  conf: 0.15
  iou: 0.45
  queue_size: 20
```

Use with:
```bash
ros2 launch ... profile:=/path/to/high_speed_profile.yaml
```

## Integration with Other ROS2 Nodes

### Example: Subscribe to Detections

```python
import rclpy
from std_msgs.msg import String
import json

class DetectionSubscriber(Node):
    def __init__(self):
        super().__init__('detection_subscriber')
        self.subscription = self.create_subscription(
            String,
            '/egc/detections_json',
            self.detection_callback,
            10
        )
    
    def detection_callback(self, msg: String):
        data = json.loads(msg.data)
        print(f"Detected {data['count']} objects")
        for det in data['detections']:
            print(f"  - {det['label']}: {det['confidence']:.2%}")
```

## Windows-Specific Notes

### File Path Format

- **YAML/XML files**: Use forward slashes `/` even on Windows
- **Command line**: Use backslashes `\` or double backslashes `\\`
- **Python**: Use raw strings `r"C:\path\to\file"`

### Python Version Management

Use Python launcher on Windows:

```powershell
# Use Python 3.11
py -3.11 green_crab_only.py ros2

# Use Python 3.13
py -3.13 green_crab_only.py ros2

# Check available Python versions
py --list-paths
```

### Environment Variables

Add to PowerShell profile for persistence:

```powershell
# $PROFILE

# ROS2 setup function
function source_ros2 {
    & "C:\dev\ros2_jazzy\setup.ps1"
    Write-Host "ROS2 environment loaded"
}

source_ros2
```

## Testing Checklist

Before deployment, verify:

- [ ] Python version matches ROS2 requirements
- [ ] All dependencies installed: `python verify_ros2_compatibility.py`
- [ ] ROS2 environment sourced correctly
- [ ] Camera driver available and publishing to `/camera/image_raw`
- [ ] Detector runs: `python green_crab_only.py ros2`
- [ ] Topics published: `ros2 topic list | grep egc`
- [ ] Messages received: `ros2 topic echo /egc/detections_json`
- [ ] Detection accuracy validated with test images
- [ ] Performance acceptable (throughput, latency)
- [ ] Error handling tested (lost messages, network issues)

## Next Steps

1. **Complete ROS2 Installation**: Follow [Windows Setup Guide](ros2/ROS2_WINDOWS_SETUP.md)
2. **Verify Compatibility**: Run `python verify_ros2_compatibility.py`
3. **Test Detector**: Run `python green_crab_only.py ros2`
4. **Monitor Topics**: Use `ros2 topic echo` to verify output
5. **Deploy to Production**: Integrate with your application

## Support & Resources

- **ROS2 Documentation**: https://docs.ros.org/
- **ROS2 Humble**: https://docs.ros.org/en/humble/
- **Vision OpenCV**: https://github.com/ros-perception/vision_opencv
- **Vision Messages**: https://github.com/ros-perception/vision_msgs
- **YOLOv8/Ultralytics**: https://docs.ultralytics.com/

## Version Information

- **Last Updated**: March 26, 2026
- **EGC Detector Version**: 1.0
- **Supported ROS2 Versions**: Humble (2022.12+), Jazzy (2024.04+)
- **Tested Platforms**: Windows 11, Ubuntu 22.04/24.04, WSL2
- **Python Versions**: 3.11, 3.13

---

For additional help, see `green_crab_ws/ros2/` directory for:
- `ROS2_WINDOWS_SETUP.md` - Detailed Windows installation
- `egc_ros2_json_bridge.py` - Fallback ROS2 bridge utility
- `verify_ros2_compatibility.py` - Compatibility checker
- `config/egc_ros2_profile.yaml` - Configuration file
