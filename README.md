# RealSense D435i for RGB-D mapping

A colour pixel tells you what the camera sees. Its aligned depth tells you
how far away it is. This ROS 2 Jazzy driver supplies both images and the
calibration RTAB-Map needs to place them in the robot frame.

## Bring up the camera

Use USB 3 and check that `lsusb` shows `8086:0b3a`. See the
[host udev rule](docs/reference.md#host-udev-rule) if access fails.
Run these commands from the Open-PiRobot root.

```bash
./Open-PiRobot.sh check realsense
./Open-PiRobot.sh create realsense
./Open-PiRobot.sh logs realsense
```

Press Ctrl+C to leave the logs. Inspect these topics in the same ROS domain.

| Under `/camera/realsense/` | What to verify |
| --- | --- |
| `color/image_raw` | The scene is visible at the configured exposure |
| `aligned_depth_to_color/image_raw` | Edges line up with the colour image |
| `color/camera_info` | Calibration and image dimensions agree |

The launch requests 640 × 480 at 30 Hz. Compare received timestamps and
rates before investigating synchronisation in SLAM. The raw depth stream
has its own optical geometry.

## Change a camera setting

Edit [realsense.launch.py](my_launch/realsense.launch.py) and rebuild with
`./Open-PiRobot.sh create realsense`. This launch reads its settings directly
from Python. Editing the legacy YAML mount alone has no effect.
Stop with `./Open-PiRobot.sh stop realsense`.

[Technical reference](docs/reference.md) · [Open-PiRobot](https://github.com/EmDonato/Open-PiRobot) · [System architecture](https://github.com/EmDonato/Open-PiRobot/blob/main/docs/architecture.md)
