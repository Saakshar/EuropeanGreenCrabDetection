# ROS2 Quick Reference - EGC Detector

## 🚀 Quick Start

### 1. Verify Your Setup

```bash
python verify_ros2_compatibility.py
```

### 2. Install ROS2 (if needed)

**Windows**:
```powershell
choco install ros2-jazzy
call C:\dev\ros2_jazzy\setup.bat
```

**Linux**:
```bash
sudo apt-get install ros-humble-desktop
source /opt/ros/humble/setup.bash
```

### 3. Install Dependencies

```bash
pip install ultralytics opencv-python numpy cv-bridge
```

### 4. Run Detector

```bash
# Using ROS2 launch
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py

# OR direct Python
python green_crab_only.py ros2
```

### 5. Monitor Topics

```bash
ros2 topic list
ros2 topic echo /egc/detections_json
```

---

## 📋 Troubleshooting

| Problem | Solution |
|---------|----------|
| `No module named 'rclpy'` | Run `verify_ros2_compatibility.py` and follow guidance |
| `ROS2 environment not set` | Source ROS2: `source /opt/ros/<distro>/setup.bash` |
| `Python version mismatch` | Use Python 3.11 (Humble) or 3.13 (Jazzy) |
| `cv_bridge not found` | Install: `pip install cv-bridge` |
| `Topics not showing up` | Check ROS2 daemon: `ros2 daemon status` |

---

## ✅ Configuration

Edit `green_crab_ws/src/GroundingDINO/ros2/config/egc_ros2_profile.yaml`:

```yaml
detector:
  python_executable: /usr/bin/python3
  script_path: ../green_crab_only.py
  conf: 0.35          # Confidence threshold
  iou: 0.45           # IOU threshold
  input_topic: /camera/image_raw
  output_topic: /egc/image_annotated
  detections_topic: /egc/detections_json
  detections2d_topic: /egc/detections_2d
  queue_size: 10
  publish_vision_msgs: true
```

---

## 📚 Documentation

- **[ROS2_COMPATIBILITY.md](./green_crab_ws/ROS2_COMPATIBILITY.md)** - Complete guide
- **[ROS2_WINDOWS_SETUP.md](./green_crab_ws/ros2/ROS2_WINDOWS_SETUP.md)** - Windows-specific
- **[ROS2_IMPROVEMENTS_SUMMARY.md](./ROS2_IMPROVEMENTS_SUMMARY.md)** - What was changed

---

## 🔧 Common Commands

```bash
# Verify compatibility
python verify_ros2_compatibility.py

# Run detector with ROS2
python green_crab_only.py ros2

# Run detector for local inference (no ROS2)
python green_crab_only.py infer

# Watch JSON output
python ros2/egc_ros2_json_bridge.py --mode watch

# Publish JSON to ROS2 topics
python ros2/egc_ros2_json_bridge.py --mode publish

# Monitor detections
ros2 topic echo /egc/detections_json

# Check all topics
ros2 topic list

# View image rate
ros2 topic hz /egc/image_annotated
```

---

## 🎯 Three Ways to Integrate with ROS2

### Method 1: Direct ROS2 (Best Performance)
```bash
ros2 launch green_crab_ws/src/GroundingDINO/ros2/launch/egc_detector.launch.py
```
✅ Native ROS2 integration  
✅ Full feature support  
❌ Requires ROS2 Python bindings  

### Method 2: Manual Python Execution
```bash
python green_crab_only.py ros2 \
  --input-topic /camera/image_raw \
  --output-topic /egc/image_annotated
```
✅ Direct control  
✅ Easy debugging  
❌ Requires ROS2 Python bindings  

### Method 3: JSON Bridge (No Bindings Required)
```bash
# Terminal 1: Run detector
python green_crab_only.py infer

# Terminal 2: Publish to ROS2
python ros2/egc_ros2_json_bridge.py --mode publish

# Terminal 3: Watch topics
ros2 topic echo /egc/detections_json
```
✅ Works without Python bindings  
✅ Windows-compatible  
❌ Slightly higher latency  

---

## 📊 Expected Output

### JSON Detection Format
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

### Topics Available
- `/camera/image_raw` - Input image (subscribe)
- `/egc/image_annotated` - Output with boxes (publish)
- `/egc/detections_json` - Detection metadata (publish)
- `/egc/detections_2d` - standardized Detection2DArray (publish, optional)

---

## 🔍 System Requirements

| Component | Windows | Linux |
|-----------|---------|-------|
| OS | Windows 10+ | Ubuntu 22.04+ |
| ROS2 | Humble/Jazzy | Humble/Jazzy |
| Python | 3.11 / 3.13 | 3.11 / 3.13 |
| RAM | 4GB min | 4GB min |
| GPU | Optional | Optional |

---

## ⚠️ Known Issues

1. **ROS2 Python bindings on Windows**: May not be available
   - Solution: Use Method 3 (JSON bridge)

2. **cv_bridge compilation**: May fail on Windows without C++ tools
   - Solution: Pre-built wheels or use JSON bridge

3. **High latency on Windows**: Network/disk limitations
   - Solution: Use WSL2 Ubuntu or native Linux

---

## 📞 Need Help?

1. Run `python verify_ros2_compatibility.py` for diagnostics
2. Check error messages - they include setup guidance
3. Read [ROS2_COMPATIBILITY.md](./green_crab_ws/ROS2_COMPATIBILITY.md)
4. See [ROS2_WINDOWS_SETUP.md](./green_crab_ws/ros2/ROS2_WINDOWS_SETUP.md) for Windows
5. Check [Troubleshooting section](#-troubleshooting) above

---

**Last Updated**: March 26, 2026  
**Status**: ✅ Full ROS2 Support - Tested and Verified
