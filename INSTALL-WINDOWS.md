# Install Faceless Shorts (Windows / Claude Code)

This is a Claude Code skill folder. It includes the Cinema 4D Character style (`styles/cinema4d-character/`).

## Install

1. Install Git for Windows if you do not already have Git Bash.
2. Open Git Bash.
3. Extract this ZIP, then run the following commands from the extracted `faceless-shorts` folder:

```bash
mkdir -p ~/.claude/skills/faceless-shorts
cp -r ./* ~/.claude/skills/faceless-shorts/
bash ~/.claude/skills/faceless-shorts/scripts/setup.sh
bash ~/.claude/skills/faceless-shorts/scripts/selftest.sh
```

4. Confirm the self-test prints `SELFTEST PASSED`.
5. Start a new Claude Code session and ask it to make a Cinema 4D Character short.

## Requirements and notes

- Node.js 22+, ffmpeg, Google Chrome, Python 3.10+.
- First setup downloads local voice and Whisper models (about 1 GB total).
- The skill renders locally using its browser/Three.js workflow; it does not require paid AI-video credits.
- If setup asks to install system packages, review the commands before approving.
