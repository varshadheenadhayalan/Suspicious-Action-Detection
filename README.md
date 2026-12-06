# Suspicious Action Detection

Real-time computer vision pipeline for identifying anomalous or suspicious human actions in video streams and recorded footage.

## How It Works

1. **Frame Ingestion:** Reads frames from video files or a live camera feed.
2. **Spatial-Temporal Feature Extraction:** Processes motion cues and visual representations across consecutive frames.
3. **Anomaly Scoring:** Classifies behavior patterns to flag potential suspicious activity.
4. **Alert & Logging:** Surfaces detections with timestamps or visual indicators for review.

## Key Scenarios

- **Perimeter & Entry Monitoring:** Highlighting unusual movement in restricted or low-traffic zones.
- **Public Space & Facility Oversight:** Assisting human operators by flagging candidate events for review.
- **Recorded Footage Triage:** Narrowing long video recordings down to segments with activity spikes.

## Quick Start

```bash
git clone [https://github.com/swathid17/Suspicious-Action-Detection.git](https://github.com/swathid17/Suspicious-Action-Detection.git)
cd Suspicious-Action-Detection
pip install -r requirements.txt
