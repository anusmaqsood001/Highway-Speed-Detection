# Highway Speed Detection

A simple video-based speed detection and tracking tool for vehicles using YOLOv8 and OpenCV.

## Overview

This project reads an input video, detects vehicles using Ultralytics YOLOv8, tracks them across frames, and estimates each vehicle's speed using a perspective transform and a fixed ground-plane scale.

The output is a new video file with:
- bounding boxes over detected vehicles
- a translucent color overlay for each vehicle
- estimated speed labels in km/h
- a speeding warning label when a vehicle exceeds the configured speed limit
- a HUD showing tracked vehicle count, speed limit, and session top speed

## Features

- Automatic dependency installation for missing Python packages
- YOLOv8 object detection and tracking with ByteTrack
- Vehicle speed estimation using bird's-eye view (BEV) projection
- Speed smoothing over a short history window for stable estimates
- Simple speeding detection threshold
- Saves a processed annotated video file with `_tracked.mp4` suffix

## Requirements

- Python 3.10+ (recommended)
- OpenCV (`opencv-python`)
- NumPy (`numpy`)
- Ultralytics YOLO (`ultralytics`)
- tqdm (`tqdm`)
- lapx (`lapx`)
- A YOLOv8 model file named `yolov8m.pt` in the project directory

## Installation

Install the required packages manually if needed:

```bash
python -m pip install opencv-python numpy ultralytics tqdm lapx
```

The script also attempts to install missing dependencies automatically when it runs.

## Usage

From the project directory, run:

```bash
python speed.py <video_file>
```

If no video file is provided, the script defaults to `speed.mp4`.

Example:

```bash
python speed.py highway_video.mp4
```

The processed output will be saved as a file named `<input_basename>_tracked.mp4`.

## Configuration

The script includes several configuration values near the top of `speed.py`:

- `VIDEO_PATH`: default input video path
- `PROCESS_WIDTH`: width to resize frames for processing
- `DETECT_IMGSZ`: image size used for YOLO inference
- `FRAME_SKIP`: how many frames to skip between detections/tracking updates
- `MODEL_NAME`: YOLO model file name (`yolov8m.pt`)
- `VEHICLE_CLASSES`: YOLO class IDs for vehicles
- `SPEED_LIMIT_KMH`: speed threshold for marking speeding vehicles
- `SMOOTHING_WINDOW`: number of recent speed estimates to average
- `LANE_WIDTH_M`: assumed real-world lane width, used to convert pixel distance to meters

If you need to adapt the detection region or perspective mapping, modify `ROAD_TRAPEZOID_FRACTIONS` and `METERS_PER_PIXEL`.

## How it works

1. The script loads the input video and resizes frames to a fixed processing width.
2. It defines a trapezoidal road region and computes a perspective transform to a bird's-eye view.
3. YOLOv8 tracks vehicles belonging to vehicle classes.
4. For each tracked object, the script computes the trajectory in BEV space and converts pixel displacement into speed.
5. The output video is annotated with speeds, warnings, and HUD metrics.

## Output

The script writes an annotated video file and prints summary information including:
- output file path
- session top speed
- track ID of the fastest detected vehicle

## Notes

- The speed estimation is approximate and depends on the chosen perspective transform and the assumed lane width.
- The current configuration supports vehicle classes: car, motorcycle, bus, and truck.
- For best results, use a video with a fixed overhead or forward-facing camera and a relatively stable road plane.

## License

This project is provided as-is for educational and experimental use.
