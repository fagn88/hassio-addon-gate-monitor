# Gate Monitor Add-on for Home Assistant

Monitor your gate status using hybrid AI vision analysis: local OpenCV comparison first, Google Gemini 3.x API only when needed.

## Features

- **Hybrid detection**: Local SSIM comparison handles ~90% of checks without API calls
- **Day/night auto-detection**: Selects correct reference images based on frame color saturation
- Captures frames from RTSP camera and crops to gate region
- **Few-shot learning** with reference images of your specific gate
- Uses Gemini Vision API (3.x only) to confirm uncertain detections
- **Confidence scoring** with configurable threshold
- **Safe fallback**: Returns "unknown" instead of false positives when API is unavailable
- Publishes status to MQTT for Home Assistant automations
- Sends snapshot with notifications when gate is open
- Auto-selects best available Gemini 3.x flash model
- Configurable check interval (default: 30 minutes)

## Installation

1. Add this repository to Home Assistant:
   - Go to **Settings** → **Add-ons** → **Add-on Store**
   - Click the menu (⋮) → **Repositories**
   - Add: `https://github.com/fagn88/hassio-addon-gate-monitor`

2. Install the **Gate Monitor** add-on

3. Configure the add-on options (see Configuration below)

4. Set up reference images (see Reference Images below)

5. Start the add-on

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `camera_name` | `exterior_frente` | Camera identifier for MQTT topics |
| `rtsp_url` | - | RTSP URL of the camera (required) |
| `check_interval_minutes` | `30` | Minutes between checks |
| `gemini_api_key` | - | Google Gemini API key (required) |
| `confidence_threshold` | `70` | Minimum confidence (50-100) to accept a detection |
| `ssim_threshold` | `0.85` | SSIM similarity threshold (0.5-1.0) for local comparison |
| `mqtt_broker` | `core-mosquitto` | MQTT broker hostname |
| `mqtt_port` | `1883` | MQTT broker port |
| `mqtt_username` | - | MQTT username |
| `mqtt_password` | - | MQTT password |
| `mqtt_topic_prefix` | `homeassistant/gate` | MQTT topic prefix |

### Getting a Gemini API Key

1. Go to https://aistudio.google.com/app/apikey
2. Create or sign in to your Google account
3. Click "Create API Key"
4. Copy the key and paste it in the add-on configuration

### Example RTSP URL

```
rtsp://username:password@192.168.1.100:554/stream1
```

## Reference Images (Few-Shot Learning)

For best accuracy, provide reference images of your gate in different states. The add-on uses these as labeled examples when asking Gemini to classify the current image.

### Setup

1. Create the reference directory:
   ```
   /media/gate-monitor/reference/
   ```

2. Add reference images (any subset works - more images = better accuracy):

   | Filename | Description |
   |----------|-------------|
   | `closed_day.jpg` | Gate closed during daytime |
   | `closed_night.jpg` | Gate closed at night |
   | `open_day.jpg` | Gate open during daytime |
   | `open_night.jpg` | Gate open at night |

3. Restart the add-on - check logs for confirmation that images were loaded

### Tips for Reference Images

- Images can be **full-frame** - the add-on automatically crops them to the same gate region used for analysis
- Capture images in different lighting conditions for robustness
- The add-on works without reference images (zero-shot mode) but accuracy is significantly better with them
- You can find snapshots saved by the add-on in `/media/gate-monitor/` to use as starting points

## MQTT Topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `homeassistant/gate/{camera_name}/status` | `open` / `closed` / `unknown` | Current gate state |
| `homeassistant/gate/{camera_name}/alert` | JSON | Alert when gate is open (includes snapshot path) |
| `homeassistant/gate/status` | `online` / `offline` | Add-on status |

### Alert Payload Example

```json
{
  "event": "gate_open",
  "camera": "exterior_frente",
  "timestamp": "2026-02-01T18:45:00",
  "snapshot": "/media/media/gate-monitor/exterior_frente_latest.jpg"
}
```

## Home Assistant Automation

Add this automation to receive notifications with the gate snapshot:

```yaml
- id: 'gate_open_notification'
  alias: "Portão Aberto - Notificação"
  triggers:
    - trigger: mqtt
      topic: "homeassistant/gate/exterior_frente/alert"
  actions:
    - action: notify.mobile_app_your_phone
      data:
        title: "⚠️ Portão Aberto"
        message: "O portão da rua está aberto!"
        data:
          image: /media/media/gate-monitor/exterior_frente_latest.jpg
          ttl: 0
          priority: high
  mode: single
```

## How It Works

1. **Capture**: Grabs a frame from the RTSP camera stream
2. **Crop**: Extracts only the gate region (upper-left corner by default)
3. **Day/night detect**: Checks frame color saturation to select correct reference images
4. **Local compare (Layer 1)**: SSIM comparison against reference images
   - High similarity to "closed" → report closed, **no API call needed**
   - High similarity to "open" → proceed to Layer 2 for confirmation
   - Inconclusive → proceed to Layer 2
5. **Gemini 3.x confirm (Layer 2)**: Sends image to Gemini Vision API (only 3.x models)
   - If rate-limited/unavailable → report "unknown" (never uses weak models)
6. **Publish**: Publishes result to MQTT
7. **Alert**: If gate is open, saves full snapshot and sends alert
8. **Wait**: Sleeps for the configured interval before next check

### Gate Region Cropping

The add-on crops the image to focus on the gate area, which:
- Improves detection accuracy
- Reduces API token usage
- Eliminates visual noise from other parts of the image

Default crop region: upper-left 25% width × 45% height

To adjust the crop region, modify `GATE_CROP` in `gate_monitor.py`:

```python
GATE_CROP = {
    "x_start": 0.0,    # Start X (0 = left edge)
    "x_end": 0.25,     # End X (0.25 = 25% from left)
    "y_start": 0.10,   # Start Y (0.10 = 10% from top)
    "y_end": 0.55,     # End Y (0.55 = 55% from top)
}
```

### Confidence Threshold

The add-on asks Gemini to return a confidence score (0-100) with each classification. Detections below the configured threshold are treated as UNKNOWN, preventing low-confidence guesses from triggering false alerts. The default threshold of 70 works well in practice - lower it if the gate is rarely detected, raise it if you still get false positives.

### SSIM Local Comparison

Before calling the Gemini API, the add-on compares the current frame against reference images using SSIM (Structural Similarity Index). This resolves most "closed" detections locally without any API call, saving quota and reducing latency.

The `ssim_threshold` (default 0.85) controls how similar the frame must be to a reference to count as a confident match. Lower it if local detection rarely matches; raise it if you get incorrect local matches.

Day vs night reference selection is automatic: the add-on measures color saturation to determine if the frame is in color (day) or grayscale/IR (night), and compares against the corresponding reference images.

### Model Selection

The add-on uses Gemini 3.x models plus Google's `*-latest` aliases (`gemini-flash-latest`, `gemini-pro-latest`), which are Google-maintained pointers to the current stable model. Older explicit versions (2.x, 1.5) produce unreliable results for gate detection and are excluded. Within the kept set, flash models are preferred over pro (better free tier limits), `*-latest` aliases sort first (always-current stable), then highest explicit version, then stable before preview. Models not suitable for vision tasks (TTS, live, image generation, lite, etc.) are automatically filtered out.

Accepting the `*-latest` aliases (added in v1.3.4) makes the add-on resilient to Google silently rotating model versions or deprecating preview models — without needing a restart.

If every available model is rate-limited or unavailable, the add-on reports "unknown" instead of falling back to weaker models — preventing false positives.

## Snapshots

Snapshots are saved to `/media/gate-monitor/`:
- `{camera_name}_latest.jpg` - Most recent alert snapshot
- `{camera_name}_{timestamp}.jpg` - Historical snapshots

Access via Home Assistant (authenticated): `/media/media/gate-monitor/{filename}`, or the Media browser. Do not use `/config/www`: `/local/` is public.

## API Token Usage

With hybrid detection, most checks are resolved locally via SSIM and never call the API. Only inconclusive or potential "open" detections trigger an API call.

**Estimated API usage** (with reference images, 48 checks/day):
- ~90% resolved locally → ~5 API calls/day
- ~1,500-2,000 tokens per API call
- ~7,500-10,000 tokens/day (~225K-300K/month)

Well within Gemini Flash free tier limits.

## Troubleshooting

### Rate Limiting (429 errors)
- With hybrid detection, API calls are much less frequent
- If rate-limited, the add-on tries other 3.x models then reports "unknown" (no false positives)
- If persistent, increase `check_interval_minutes`
- Create a new API key if daily quota is exhausted

### False Positives (Gate reported as open when closed)
1. Add reference images to `/media/gate-monitor/reference/`
2. Increase `confidence_threshold` (try 80 or 85)
3. Verify the gate is clearly visible in the cropped region
4. Check add-on logs for SSIM scores and confidence values to tune thresholds
5. Take new reference images from the add-on's own snapshots for better SSIM matching

### Wrong Detection
- Verify the gate is visible in the cropped region
- Check add-on logs to see which model is being used
- Adjust `GATE_CROP` coordinates if needed
- Add more reference images for different lighting conditions

### No Notifications
- Verify MQTT is connected (check logs)
- Ensure automation is created and enabled
- Check that snapshots are saved in `/media/gate-monitor/`

## Files

```
gate-monitor-addon/
├── repository.json          # Add-on repository metadata
├── README.md                 # This file
└── gate-monitor/
    ├── config.yaml           # Add-on configuration schema
    ├── build.yaml            # Multi-architecture build config
    ├── Dockerfile            # Container definition
    ├── requirements.txt      # Python dependencies
    ├── gate_monitor.py       # Main application
    ├── CHANGELOG.md          # Version history
    └── rootfs/
        └── etc/services.d/gate-monitor/
            └── run           # S6-overlay service script
```

## Support

Report issues at: https://github.com/fagn88/hassio-addon-gate-monitor/issues

## License

MIT License
