# European Green Crab Detector

This repository contains a YOLO-based European Green Crab (EGC) detector with:
1. Image inference
2. Model training
3. ROS2 streaming inference

Primary entrypoint:
`green_crab_ws/src/GroundingDINO/green_crab_only.py`

## 1. New System Setup

### Prerequisites
1. Python 3.11 (recommended for ROS2 Python compatibility)
2. Conda (recommended) or venv
3. ROS2 (optional, only needed for ROS mode)

### Environment Setup

```bash
conda create -n green_crab python=3.11 -y
conda activate green_crab
pip install -r green_crab_ws/requirements.txt
```

### Verify Installation

```bash
python green_crab_ws/src/GroundingDINO/green_crab_only.py doctor --strict --ros
```

If ROS is not installed on this machine, run:

```bash
python green_crab_ws/src/GroundingDINO/green_crab_only.py doctor --strict --no-ros
```

## 2. Run Inference (Images)

1. Put input images in `green_crab_ws/src/GroundingDINO/input_image/`
2. Run:

```bash
python green_crab_ws/src/GroundingDINO/green_crab_only.py infer --conf 0.35 --iou 0.45
```

Outputs:
1. Annotated images: `green_crab_ws/src/GroundingDINO/output_image/`
2. Detection JSON: `green_crab_ws/src/GroundingDINO/imported_data_detections.json`

## 3. Train Model (Imported Data Only)

Training must use data prepared from imported_data only.

Step 1: build YOLO dataset from imported_data export:

python green_crab_ws/src/GroundingDINO/prepare_imported_data_yolo.py --imported-dir imported_data --json 2D-on-2D_annotations_export.json --out imported_yolo_dataset --force

Step 2: train from generated imported-data YAML:

python green_crab_ws/src/GroundingDINO/green_crab_only.py train --data green_crab_ws/src/GroundingDINO/imported_yolo_dataset/data.yaml --epochs 120 --imgsz 960 --batch 8 --device 0

For CPU-only training, use --device cpu and reduce batch size if needed.

Deploy latest trained best weights into runtime location:

```bash
python green_crab_ws/src/GroundingDINO/green_crab_only.py deploy
```

## 4. ROS2 Compatibility and Run

The detector supports native ROS2 mode in the same entrypoint.

### ROS2 Topics
1. Input image topic: `/camera/image_raw`
2. Output annotated image topic: `/egc/image_annotated`
3. Output JSON detections topic: `/egc/detections_json`
4. Output vision messages topic: `/egc/detections_2d`

### Run ROS2 Detector (direct command)

```bash
python green_crab_ws/src/GroundingDINO/green_crab_only.py ros2 \
  --input-topic /camera/image_raw \
  --output-topic /egc/image_annotated \
  --detections-topic /egc/detections_json \
  --detections2d-topic /egc/detections_2d
```

### Run ROS2 Detector (Windows helper script)

PowerShell:

```powershell
$env:ROS2_SETUP_PATH = "C:\dev\ros2_jazzy\setup.ps1"
powershell -ExecutionPolicy Bypass -File green_crab_ws/src/GroundingDINO/ros2/run_detector_ros2.ps1
```

## 5. Minimal Project Structure

Required runtime/training assets:
1. `green_crab_ws/requirements.txt`
2. `green_crab_ws/src/GroundingDINO/green_crab_only.py`
3. `green_crab_ws/src/GroundingDINO/weights/egc_yolov8.pt`
4. `green_crab_ws/src/GroundingDINO/input_image/`
5. `green_crab_ws/src/GroundingDINO/output_image/`
6. `green_crab_ws/src/GroundingDINO/imported_data/` and a YOLO data.yaml generated from it (for training)
7. `green_crab_ws/src/GroundingDINO/ros2/` (for ROS workflows)

## 6. Notes

1. For ROS2 on Windows, ensure your ROS distro and Python ABI match (Python 3.11 recommended).
2. If vision_msgs is unavailable, ROS mode still runs and publishes JSON detections.
3. Training/validation dataset defaults point to imported_yolo_dataset generated from imported_data.
4. imported_data must exist at green_crab_ws/src/GroundingDINO/imported_data with export JSON plus image files.
