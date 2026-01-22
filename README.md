# work-track

CLI for logging daily work activities. Append-only text entries with timestamps.

Features:
- Text input from args or stdin
- Voice recording via sox + Google Speech-to-Text
- Optional Gemini summarization (interactive prompt to save/edit/retry/cancel)

## Install

```bash
# Dependencies
brew install sox

# Python env
python3 -m venv ~/python-envs/work-track
~/python-envs/work-track/bin/pip install -r requirements.txt

# Install script (symlink so edits to source apply immediately)
ln -sf "$(pwd)/work-track" ~/.local/bin/work-track

# Update shebang to your venv path
sed -i '' '1s|.*|#!/path/to/your/python-envs/work-track/bin/python3|' work-track
```

## GCP Setup

Enable APIs in your project:
- Cloud Speech-to-Text API
- Vertex AI API

Auth:
```bash
gcloud auth application-default login
```

## Config

Create `~/.config/work-track/config.yaml`:

```yaml
gcp_project: your-project-id
```

Optional settings (with defaults):
```yaml
gcp_location: us-central1
gemini_model: gemini-2.0-flash
work_dir: ~/work_tracking
summarize_prompt: |
  Summarize this work log entry into a brief, concise statement.
  Keep it under 15 words. Use past tense. No filler words.

  Entry: {text}

  Summary:
```

## Usage

```bash
# Add text entry
work-track "Fixed nginx config for proxy timeouts"

# Voice entry
work-track -v

# Voice + Gemini summarization
work-track -vg

# Example voice session:
# $ work-track -vg
# Recording... press Enter when done
# [Recording for 12 seconds]
#
# Transcription: "Spent the morning debugging the kubernetes ingress controller issues"
# Summarizing...
# Summary: "Debugged kubernetes ingress controller issues"
#
# [s]ave, [e]dit, [r]etry, [c]ancel? s
# ✓ /Users/you/work_tracking/2026/01/22.txt

# Show today's entries
work-track -s

# Show yesterday's (or Friday if Monday)
work-track -y

# Compress text (abbreviates common words)
work-track -c "Updated the production database configuration"
```

## Output

Entries stored in `~/work_tracking/YYYY/MM/DD.txt`:

```
09:15:32 - Fixed nginx config for proxy timeouts
10:42:18 - Reviewed PR for terraform module updates
14:30:45 - Standup: discussed migration timeline
```

## Flags

| Flag | Description |
|------|-------------|
| `-s, --show` | Show today's entries |
| `-y, --yesterday` | Show yesterday's entries |
| `-v, --voice` | Record and transcribe voice |
| `-g, --summarize` | Summarize with Gemini |
| `-c, --compress` | Abbreviate common words |
| `-t, --test` | Test compression without saving |
