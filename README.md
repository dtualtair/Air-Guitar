# Air-Guitar

Air-Guitar is an open-source, MediaPipe-powered project that lets you “strum” an invisible guitar using hand gestures. Leveraging real-time hand tracking, it maps finger positions and movements to MIDI guitar sounds—no physical instrument required. Ideal for creative demos, live performances, and interactive installations.

## Key Features

**MediaPipe Hand Tracking**  
Uses Google’s MediaPipe framework to detect hand landmarks at >30 FPS, ensuring smooth, low-latency gesture recognition.

**Gesture-to-String Mapping**  
Translates specific hand poses and strumming motions into guitar string plucks, chord changes, and bends.

**MIDI Output**  
Outputs standard MIDI messages compatible with any software or hardware synthesizer.

**Customizable Gestures**  
Define your own gestures and mappings in a YAML configuration file. Assign finger poses to notes, chords, control changes, and effects.

**Cross-Platform Compatibility**  
Runs on Windows, macOS, and Linux. Tested with standard webcams and USB MIDI interfaces.

## Getting Started

### Prerequisites

- Python 3.8+  
- `pip`  
- Webcam or camera input  
- MIDI interface (virtual port like loopMIDI or hardware)

### Installation

```bash
git clone https://github.com/dtualtair/Air-Guitar.git
cd Air-Guitar
pip install -r requirements.txt
```

### Configuration

1. Copy the sample config:
   ```bash
   cp config/sample_config.yaml config/config.yaml
   ```
2. Edit `config/config.yaml` to adjust:
   - `camera`: device index or video file path  
   - `midi_port`: output port name  
   - `gestures`: map MediaPipe landmark patterns to MIDI notes/chords  

Example gesture mapping:
```yaml
gestures:
  open_hand:
    type: chord
    notes: [60, 64, 67]    # C major
  finger_strum:
    type: note
    note: 64              # E4
    velocity: 100
```

### Usage

Run the application:

```bash
python main.py --config config/config.yaml
```

Controls:
- Press **Space** to toggle tracking  
- Press **Esc** to exit  

On launch, Air-Guitar:
1. Opens the camera feed  
2. Detects hand landmarks via MediaPipe  
3. Recognizes gestures and strumming motions  
4. Sends corresponding MIDI events  

## Project Structure

```
Air-Guitar/
├── config/
│   └── sample_config.yaml   # Example gesture mappings
├── airguitar/
│   ├── telemetry.py         # (Optional) Flight telemetry integration
│   ├── handtrack.py         # MediaPipe Hand Tracking module
│   ├── gesture.py           # Gesture detection logic
│   └── midi_out.py          # MIDI output interface
├── main.py                  # Entry point
├── requirements.txt         # Python dependencies
├── README.md                # Project overview
└── tests/                   # Unit and integration tests
```

---

**Made with ❤️ by DTU Altair**

