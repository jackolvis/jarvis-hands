# jarvis-hands

A browser demo of a hand-tracking workspace for Jarvis. It uses a webcam or phone camera, with Google's MediaPipe following 21 points on each hand.

Modes:
- **Workspace**: pinch to move glass panes, stretch with both hands to resize or open the pane behind, and drop panes on Trash.
- **Hologram**: spin and zoom wireframe 3D models with your hands.
- **Lights**: clap, snap, then point at a light to toggle it. The lights are virtual; hook real ones into `window.jarvis.onLightChange`.
- **Orb Strike**: pop orbs with your fingertips.
- **Target Range**: point your index finger to project a laser; any target the beam touches is destroyed. Chain hits for a combo.

Open `index.html` from an https site or from `localhost` (for example `python3 -m http.server 8000`), because browsers only give the camera to those. Without a camera, use touch or the mouse. Sensitivity settings are in `CFG` at the top of the script.
