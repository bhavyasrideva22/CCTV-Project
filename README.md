# AI Based CCTV Incident Narrative Summarizer

AI-powered surveillance video analyzer using Google Gemini Vision.

## Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the app
python app.py
```

Then open: http://localhost:5000

## What it does

- Upload any CCTV/surveillance video (MP4, AVI, MOV, MKV, WEBM)
- Extracts up to 16 evenly-spaced frames covering the full duration
- Sends all frames to Gemini Vision with a forensic analyst prompt
- Returns a structured incident report with:
  - Chronological event log
  - Individual behavior analysis
  - Severity rating (NORMAL / MINOR / SIGNIFICANT / CRITICAL)
  - Limitations & uncertainty

## Accuracy features

- `temperature=0.1` — extremely low creativity, maximum factual output
- 16 frames sampled across full video for comprehensive temporal coverage
- Forensic prompt enforces neutral, evidence-based language
- Frames sent with timestamps so model reasons about time progression
- Model auto-selects best available Gemini (2.5-flash → 2.0-flash fallback)

## Notes

- API key is embedded; set `GEMINI_API_KEY` env variable to override
- Works on free tier (Gemini 2.0-flash or 2.5-flash-lite)
- No custom training required
