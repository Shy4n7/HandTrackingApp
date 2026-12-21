# Hand Tracking App

**Real-time hand tracking from a webcam: finds 21 landmarks per hand and draws the skeleton, using MediaPipe and OpenCV.**

![Two hands tracked with landmarks and skeleton drawn](docs/demo.gif)

*Recorded by running the app on frames built from MediaPipe's public sample hand photos, not a live webcam.*

## Features

- Tracks up to two hands at once with 21 landmarks each
- Draws the hand skeleton on the live video
- Highlights the tip of the index finger, the usual starting point for a gesture pointer
- Runs locally on the CPU

## Tech stack

Python, MediaPipe Hands, OpenCV

## How to run

You need Python 3.9 to 3.12 and a webcam. The pinned MediaPipe version has no build for Python 3.13 or newer.

```bash
git clone https://github.com/Shy4n7/HandTrackingApp.git
cd HandTrackingApp
pip install -r requirements.txt
python src/hand_tracking_app.py
```

Press `Esc` to quit.

## How it works

1. OpenCV reads a frame, mirrors it, and converts it from BGR to RGB.
2. MediaPipe finds the palm, then predicts 21 landmarks for each hand, as positions between 0 and 1.
3. The app draws the skeleton and converts landmark 8 (index fingertip) to pixels to mark it.

## Results

No accuracy or speed benchmark has been run for this project.

## What I learned

- MediaPipe expects RGB while OpenCV reads BGR, so the colour conversion is needed for every frame.
- Landmarks are normalized, so they have to be multiplied by the frame size before drawing.
- Unpinned dependencies break projects: newer MediaPipe releases removed `mp.solutions`, which this app uses, so the version is now fixed in `requirements.txt`.

I used the same idea in [VirtualKeyboardApp](https://github.com/Shy4n7/VirtualKeyboardApp) and [SpaceFlyGame](https://github.com/Shy4n7/SpaceFlyGame).

## License

[MIT](LICENSE)
