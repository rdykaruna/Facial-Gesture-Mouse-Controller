# Facial Gesture Mouse Controller

A hands-free accessibility control system that enables mouse movement and clicking through facial gestures and eye movements, powered by MediaPipe's advanced face landmark detection.

## Overview

This project implements an intelligent accessibility controller that allows users to control their computer mouse and perform clicks using natural facial expressions and eye movements. It's designed to provide an inclusive computing experience for individuals with limited hand mobility or those seeking alternative input methods.

## Features

- **Head-Tracking Mouse Movement**: Control cursor position by moving your head, with high sensitivity for vertical movement
- **Eye Blink Detection**: Perform left clicks by closing your left eye
- **Smile-Based Scrolling**: 
  - Scroll down by smiling alone
  - Scroll up by smiling and closing your right eye simultaneously
- **Natural Blink Handling**: Distinguishes between intentional gestures and natural blinking to prevent accidental triggers
- **Real-Time Gesture Recognition**: Smooth, responsive gesture detection at 30+ FPS
- **Visual Feedback**: On-screen status display showing current action (Moving, Left Clicked, Scrolling, etc.)

## Requirements

- Python 3.8+
- Webcam/Camera input device
- Windows/macOS/Linux system with `pyautogui` support

### Dependencies

- **mediapipe** - Face landmark detection and gesture analysis
- **opencv-python** - Video capture and frame processing
- **numpy** - Numerical computations and interpolation
- **pyautogui** - Mouse and keyboard automation

## Installation

1. **Clone or download the project**
   ```bash
   cd "d:\ML AND DL PROJECTS\mouse"
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv moenv
   moenv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install mediapipe opencv-python numpy pyautogui
   ```

4. **Download the face landmarker model**
   - Ensure `face_landmarker.task` is present in the project directory
   - Download from: https://developers.google.com/mediapipe/solutions/vision/face_landmarker

## Usage

### Running the Controller

Execute the Jupyter notebook or Python script:

```bash
jupyter notebook main.ipynb
```

Or run as a standalone Python script:
```bash
python main.ipynb  # (convert to .py first)
```

### Controls

| Gesture | Action |
|---------|--------|
| Head Movement | Move cursor |
| Left Eye Blink | Left click |
| Smile + Right Eye Blink | Scroll up |
| Smile Only | Scroll down |
| Natural Blink (Both Eyes) | No action (recognized and ignored) |

### Exiting

Press **ESC** key to exit the application

## Technical Details

### Core Components

**1. Face Landmark Detection**
- Uses MediaPipe FaceLandmarker to detect 468 facial landmarks
- Tracks nose position (landmark #4) for cursor movement
- Operates in VIDEO mode for real-time processing

**2. Gesture Recognition**
- Extracts blend shapes (facial expression metrics) from MediaPipe
- Monitors:
  - `eyeBlinkLeft` & `eyeBlinkRight` for eye closure
  - `mouthSmileLeft` & `mouthSmileRight` for smile detection
- Thresholds: Blink > 0.5, Smile > 0.4 (averaged)

**3. State Machine**
- Maintains state flags to prevent double-clicking
- Tracks whether eyes were previously closed
- Prevents accidental triggers from natural blinks

**4. Cursor Mapping**
- Horizontal range: 0.3 to 0.7 (normal sensitivity)
- Vertical range: 0.3 to 0.7 (high sensitivity for better control)
- Linear interpolation to screen coordinates

### Performance Optimizations

- Video timestamp-based processing for smooth gesture detection
- PyAutoGUI pause disabled (`_pause=False`) for responsive mouse movement
- Real-time processing without frame buffering

## Configuration

To adjust gesture sensitivity, modify these thresholds in the code:

```python
left_blink = blendshapes.get("eyeBlinkLeft", 0)
right_blink = blendshapes.get("eyeBlinkRight", 0)
smile_l = blendshapes.get("mouthSmileLeft", 0)
smile_r = blendshapes.get("mouthSmileRight", 0)
is_smiling = (smile_l + smile_r) / 2 > 0.4  # Adjust threshold here
```

## Troubleshooting

**Issue**: Face not detected
- Ensure good lighting conditions
- Position face clearly in front of camera
- Check camera permissions

**Issue**: Cursor movement is jittery
- Reduce background movement
- Ensure stable head position
- Close unnecessary applications

**Issue**: False gesture detections
- Increase gesture thresholds for stricter detection
- Keep face neutral when not intentionally performing gestures

## Accessibility Notes

This controller is designed for:
- Users with limited hand mobility
- Individuals with motor disabilities
- Alternative input method exploration
- Accessibility research and development

## Project Structure

```
mouse/
├── main.ipynb                 # Main Jupyter notebook with full implementation
├── face_landmarker.task       # MediaPipe face detection model
├── moenv/                     # Python virtual environment
└── README.md                  # This file
```

## Future Enhancements

- [ ] Right-click support via additional gesture
- [ ] Double-click detection
- [ ] Gesture calibration interface
- [ ] Settings configuration panel
- [ ] Multi-face support
- [ ] Gesture recording and replay
- [ ] Performance metrics dashboard

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is provided as-is for educational and accessibility purposes.

## References

- **MediaPipe Face Landmarker**: https://developers.google.com/mediapipe/solutions/vision/face_landmarker
- **PyAutoGUI Documentation**: https://pyautogui.readthedocs.io/
- **OpenCV**: https://opencv.org/

## Support

For issues, questions, or suggestions, please refer to the project documentation or create an issue in the repository.

---

**Last Updated**: January 2026  
**Version**: 1.0
