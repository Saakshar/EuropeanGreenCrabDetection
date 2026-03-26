# ROS2 Integration Guide for Windows

This guide ensures full ROS2 compatibility for the EGC (Emerald Green Crab) Detector system.

## System Requirements

- **OS**: Windows 10/11
- **ROS2 Distro**: Humble or Jazzy (Jazzy recommended for Python 3.13 support)
- **Python**: 3.11 (Humble), 3.13 (Jazzy)
- **Tools**: Visual Studio Build Tools (C++ required for some packages)

## Installation Steps

### 1. Install ROS2 (Windows)

**Option A: Using Chocolatey (Recommended)**

```powershell
# Install with Chocolatey (assumes admin terminal)
choco install ros2-humble
# or for Jazzy:
choco install ros2-jazzy
```

**Option B: Manual Installation**

Download from: https://docs.ros.org/en/humble/Installation/Windows-Install-Binary.html

1. Download the ROS2 Windows installer
2. Run the installer and follow prompts
3. Default installation path: `C:\dev\ros2_<distro>\`

### 2. Verify ROS2 Installation

```powershell
# Open Command Prompt or PowerShell
cd C:\dev\ros2_humble

# Source the setup script
call setup.bat

# Verify installation
ros2 --version
# Should output: ROS 2 <distro> (<year><month>)
```

### 3. Set up Python Environment

ROS2 on Windows requires a matching Python version:

```powershell
# Check Python version used by ROS2
python --version

# Install/activate the correct Python version
# Humble: Python 3.11
# Jazzy: Python 3.13

# (Optional) Create virtual environment with matching Python
python -m venv C:\dev\ros2_env
C:\dev\ros2_env\Scripts\activate
```

### 4. Install CV Bridge and Vision Messages

```powershell
# Make sure ROS2 is sourced first
call C:\dev\ros2_humble\setup.bat

# Install required packages
pip install --upgrade pip
pip install opencv-python numpy

# Install ROS2 Python packages
pip install cv-bridge vision-msgs

# For YOLOv8 and other AI packages
pip install ultralytics
```

### 5. Configure EGC Project for ROS2

Edit `green_crab_ws/src/GroundingDINO/ros2/config/egc_ros2_profile.yaml`:

```yaml
detector:
  # Use full path to Python executable (from your ROS2 installation)
  python_executable: C:/dev/ros2_humble/Scripts/python.exe
  
  # Or use the ROS2 Python:
  python_executable: python3.11  # or python3.13 for Jazzy
  
  script_path: ../green_crab_only.py
  conf: 0.35
  iou: 0.45
  input_topic: /camera/image_raw
  output_topic: /egc/image_annotated
  detections_topic: /egc/detections_json
  detections2d_topic: /egc/detections_2d
  queue_size: 10
  publish_vision_msgs: true
```

## Running the Detector with ROS2

### Method 1: Direct ROS2 Launch (Recommended)

```powershell
# Terminal 1: Source ROS2 and setup environment
call C:\dev\ros2_humble\setup.bat
cd C:\Users\PATEL\OneDrive\Desktop\MATEROV-AI_Imaging\green_crab_ws\src\GroundingDINO

# Launch the detector
ros2 launch ros2/launch/egc_detector.launch.py

# Optional: Override profile
ros2 launch ros2/launch/egc_detector.launch.py profile:=C:/custom/path/profile.yaml
```

### Method 2: Direct Python Execution

```powershell
# Terminal 1: Source ROS2
call C:\dev\ros2_humble\setup.bat

# Run detector in ROS2 mode
python green_crab_only.py ros2 \
    --conf 0.35 \
    --iou 0.45 \
    --input-topic /camera/image_raw \
    --output-topic /egc/image_annotated \
    --detections-topic /egc/detections_json \
    --detections2d-topic /egc/detections_2d \
    --publish-vision-msgs
```

### Method 3: JSON Bridge (No ROS2 Python Bindings Required)

If ROS2 Python bindings aren't available on Windows:

```powershell
# Terminal 1: Run detector without ROS2 integration
python green_crab_only.py infer --model weights/egc_yolov8.pt

# Terminal 2: Watch and publish detections via JSON bridge
python ros2/egc_ros2_json_bridge.py --mode watch \
    --input-json imported_data_detections.json \
    --interval 0.5
```

## Monitoring ROS2 Topics

In a separate terminal (with ROS2 sourced):

```powershell
# List available topics
ros2 topic list

# View message content
ros2 topic echo /egc/detections_json

# View topic info
ros2 topic info /egc/image_annotated
```

## Environment Variables

Add to your `.bashrc` or PowerShell profile for persistence:

```powershell
# PowerShell profile location: $PROFILE

# ROS2 setup
$ROS2_DISTRO = "humble"  # or "jazzy"
$ROS2_HOME = "C:\dev\ros2_$ROS2_DISTRO"

# Function to source ROS2
function source_ros2 {
    & "$ROS2_HOME\setup.ps1"
    Write-Host "ROS2 ($ROS2_DISTRO) environment loaded"
}
```

## Troubleshooting

### Issue: "No module named 'rclpy'" or "_rclpy_pybind11 not found"

**Cause**: ROS2 Python bindings not properly installed for current Python version

**Solution**:
1. Verify Python version matches ROS2 requirements
2. Reinstall cv_bridge: `pip install --force-reinstall --no-cache-dir cv-bridge`
3. Check ROS2 installation: `ros2 doctor --report`
4. Use JSON bridge method as fallback

### Issue: "ImageTransportError" or CV Bridge failures

**Solution**:
```powershell
call C:\dev\ros2_humble\setup.bat
pip install --upgrade cv-bridge
```

### Issue: Launch file not found or paths incorrect

**Solution**:
1. Use absolute paths in `egc_ros2_profile.yaml`
2. Verify path format (Windows: `C:/path/to/file` not `C:\path\to\file`)
3. Check file permissions

### Issue: Vision messages not available

**Solution**:
```powershell
pip install vision-msgs
# or use --no-publish-vision-msgs flag for ROS2 mode
python green_crab_only.py ros2 --no-publish-vision-msgs
```

## Diagnostics

Run the built-in doctor command:

```powershell
# Check all dependencies
python green_crab_only.py doctor --ros

# Full diagnostic
ros2 doctor
```

## Performance Tips

1. **Use Ubuntu on WSL2** (Windows Subsystem for Linux) for better ROS2 support
2. **Reduce queue size** if memory is limited: `--queue-size 5`
3. **Monitor CPU/GPU**: ROS2 detection runs on same machine, takes computational resources
4. **Use JSON bridge** for Windows if Python bindings cause issues

## Platform Specifics

### Windows-Specific Notes

- File paths should use forward slashes (`/`) in XML/YAML files
- Use `.bat` files to source ROS2 setup (not `.bash`)
- Admin privileges required for some ROS2 features
- Real-time performance is better on Linux/WSL2

### WSL2 Alternative (Recommended)

```bash
# Install ROS2 on Ubuntu in WSL2
curl -sSL https://raw.githubusercontent.com/ros/ros.org/master/index.html -o - | grep -oP 'https://repo.ros2.org[^"]*key.gpg'
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F42ED6FBAB17C654

# Follow standard ROS2 Linux installation
```

## Next Steps

1. Complete all installation steps above
2. Run the detector in ROS2 mode
3. Monitor topics with `ros2 topic echo`
4. Integrate with your camera driver/simulator
5. Test vision_msgs if using advanced features

## Support Resources

- ROS2 Official Docs: https://docs.ros.org/en/humble/
- ROS2 Windows Guide: https://docs.ros.org/en/humble/Installation/Windows-Install-Binary.html
- CV Bridge: https://github.com/ros-perception/vision_opencv
- Vision Messages: https://github.com/ros-perception/vision_msgs

---

**Last Updated**: March 26, 2026
**ROS2 Minmum Version**: Humble (2022.12)
**Tested Platforms**: Windows 11, WSL2 Ubuntu, Ubuntu 22.04
