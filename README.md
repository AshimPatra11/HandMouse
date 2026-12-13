# Hand Gesture Mouse

Control your Windows PC with your hand. Hand Gesture Mouse uses your webcam to move the cursor, click, and open apps with finger gestures. No extra hardware needed.

**Website:** https://ashimpatra11.github.io/HandMouse/
**Download:** [HandMouse.zip (latest release)](https://github.com/AshimPatra11/HandMouse/releases/latest/download/HandMouse.zip)

## Features

- Move the mouse cursor with your index finger
- Double click, right click, and minimize windows with hand poses
- Open Calculator, Chrome, WhatsApp, YouTube, ChatGPT and Command Prompt with your other hand
- Works with any normal webcam

## Gestures

In the finger codes below, the digits go from thumb to little finger, and `1` means the finger is up.

### Right hand: mouse (instant)

| Code | Fingers | Action |
|---|---|---|
| `01000` | Index | Move the cursor |
| `01100` | Index + middle | Double click |
| `11000` | Thumb + index | Right click |
| `11111` | All five | Minimize window |

### Left hand: apps (hold for 2 seconds, 5 second cooldown)

| Code | Fingers | Action |
|---|---|---|
| `10000` | Thumb | Open Calculator |
| `01000` | Index | Open Chrome |
| `01100` | Index + middle | Open WhatsApp |
| `11000` | Thumb + index | Open YouTube |
| `01110` | Index + middle + ring | Open ChatGPT |
| `11111` | All five | Open Command Prompt |

## Install (no coding needed)

1. Download **HandMouse.zip** from the [latest release](https://github.com/AshimPatra11/HandMouse/releases/latest).
2. Right-click the zip and choose **Properties**. If you see an **Unblock** box at the bottom, tick it and click **OK**.
3. Right-click the zip again, choose **Extract All**, and open the extracted `HandMouse` folder. Don't run it from inside the zip.
4. Double-click **Start HandMouse.bat**. A black window opens and stays open while the app runs. The first start takes 15 to 20 seconds.
5. Show your hand to the camera. Press **Q** in the camera window to quit.

Keep `Start HandMouse.bat`, `HandMouse.exe` and the `_internal` folder together in the same folder.

### If it doesn't open

- Close any other app that uses the camera (Zoom, Teams, the Camera app).
- Close any old HandMouse window or end `HandMouse` in Task Manager. A copy that is already running holds the camera.
- Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**.
- The app is not signed with a paid publisher certificate. On PCs with **Smart App Control** turned on, Windows can block unsigned apps completely. In that case, run the app from source (below).

## Run from source

You need **Python 3.11** (newer Python versions don't work with the MediaPipe version used here).

```
py -3.11 -m pip install mediapipe==0.10.21 opencv-python==4.11.0.86 "numpy<2" pyautogui
py -3.11 hand_mouse.py
```

## Build the .exe yourself

```
py -3.11 -m pip install pyinstaller
py -3.11 -m PyInstaller --onedir --name HandMouse --collect-all mediapipe hand_mouse.py
```

The app is created in `dist/HandMouse/`.

## Tips

- Use good light and keep your hand about an arm's length from the camera.
- Close other apps that use the camera, such as Zoom or Teams.
- The Chrome and WhatsApp gestures need those apps installed on the PC.

## Requirements

- Windows 10 or 11
- A webcam

## Built with

Python, OpenCV, MediaPipe, NumPy and PyAutoGUI.

## Author

Built by Ashim Patra.
