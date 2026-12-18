# Shova Heart

3D rotating neon pink heart formed by custom phrases (`shova`, `sanjana`, `pakhi`, `I love you`, `jan`, `moyna`, `bou`, `my wife`), rendered with Python (`numpy` + `pygame`).

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Interactive window
python src/shova_heart.py

# Export MP4 video (1080x1920, 30 FPS)
python src/shova_heart.py --export social --scale 1.0
```
