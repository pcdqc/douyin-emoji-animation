# Douyin Emoji Animation

[![AI Agent Skill](https://img.shields.io/badge/AI_Agent-Skill-blue)](https://github.com/pcdqc/douyin-emoji-animation)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Compatible-blue)](https://openclaw.ai)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-blue)](https://claude.ai)
[![Codex](https://img.shields.io/badge/Codex-Compatible-blue)](https://openai.com/codex)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Transform static emojis and stickers into animated videos optimized for Douyin (抖音) and TikTok. Create viral-style shake effects, pulse animations, and engaging short video content.

## Features

- 🎯 **Shake Effects:** Viral meme-style wobble animations
- 💓 **Pulse Animations:** Beating, breathing, and rhythmic motion
- 🎨 **Morph Transitions:** Shape-shifting animations
- ⚡ **Glitch Aesthetics:** RGB split and distortion effects
- 🔄 **Seamless Loops:** Perfect for background content
- 📦 **Batch Processing:** Animate multiple emojis at once

## Installation

### OpenClaw
```bash
cd ~/.openclaw/workspace/skills/
git clone https://github.com/pcdqc/douyin-emoji-animation.git
```

### Claude Code
```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/pcdqc/douyin-emoji-animation.git
```

### OpenAI Codex
```bash
mkdir -p ~/.codex/skills
cd ~/.codex/skills
git clone https://github.com/pcdqc/douyin-emoji-animation.git
```

## Requirements

```bash
# Install ImageMagick
brew install imagemagick          # macOS
sudo apt-get install imagemagick  # Ubuntu/Debian

# Install ffmpeg
brew install ffmpeg               # macOS
sudo apt-get install ffmpeg       # Ubuntu/Debian

# Verify installation
convert --version
ffmpeg -version
```

## Quick Start

### Single Emoji Shake

```bash
# Input: laughing_emoji.png (512x512 transparent PNG)

# Generate shake animation
for i in {0..7}; do
  ox=$((RANDOM % 30 - 15))
  oy=$((RANDOM % 30 - 15))
  convert laughing_emoji.png -roll +${ox}+${oy} frame_$i.png
done

# Compile to Douyin format (1080x1920)
ffmpeg -i frame_%d.png -vf "fps=30,format=yuv420p" -c:v libx264 output.mp4
```

### Batch Process Multiple Emojis

```bash
# Animate all PNGs in folder
for emoji in *.png; do
  # Apply shake effect
  ./animate_shake.sh "$emoji"
  sleep 2
done
```

## Animation Types

| Type | Best For | Complexity |
|------|----------|------------|
| **Shake** | Memes, reactions | Low |
| **Pulse** | Hearts, beats | Low |
| **Morph** | Transformations | Medium |
| **Glitch** | Cyberpunk aesthetic | Medium |
| **Physics** | Bouncing, falling | High |

## Douyin Format Specs

- **Aspect Ratio:** 9:16 (vertical)
- **Resolution:** 1080x1920
- **Duration:** 3-15 seconds (optimal: 5-7s)
- **Frame Rate:** 30fps
- **Format:** MP4 (H.264)
- **File Size:** < 20MB for upload

## Example Usage

### Create Viral Shake Effect

```
User: "Make this emoji shake like viral videos"

AI:
1. Validate input (512x512 PNG)
2. Generate 8 frames with random offsets
3. Compose to 1080x1920 canvas
4. Compile 5s video at 30fps
5. Output: laughing_shake.mp4
```

### Batch Animate Collection

```
User: "Animate these 10 stickers for my videos"

AI:
1. Process each PNG with pulse effect
2. Generate 10 MP4 files
3. Average duration: 3-5 seconds each
4. Total time: ~10 minutes
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Pixelated output | Use larger input (400x400px min) |
| Jagged edges | Use PNG with transparency |
| Wrong aspect ratio | Force 1080x1920 canvas |
| Large file size | Reduce duration or bitrate |
| Jerky animation | Use consistent 30fps |

## Advanced Effects

### With Runway ML
```bash
# Upload to Runway for AI-powered morphing
runway-gen2 --input emoji.png --prompt "bouncing animation"
```

### With After Effects (Complex Physics)
- Use for professional-grade animations
- Export with Bodymovin for web
- Render to MP4 for Douyin

## Limitations

**Best for:**
- ✅ Quick meme/reaction content
- ✅ Social media stickers
- ✅ Prototyping ideas
- ✅ Batch simple effects

**Not for:**
- ❌ Professional client work
- ❌ Complex narrative animation
- ❌ Real-time applications
- ❌ High-res film output

## Disclaimer

- Respect content creator rights
- Don't animate copyrighted characters without permission
- Use for personal/non-commercial projects primarily
- Check Douyin's content guidelines before uploading

## License

MIT License - see [LICENSE](LICENSE) file

## Related Skills

- [tts-maker](https://github.com/pcdqc/tts-maker) - Add voiceover
- [kuaishou-video-processor](https://github.com/pcdqc/kuaishou-video-processor) - Download videos
- [video-editing](https://github.com/pcdqc/video-editing) - Combine with other footage

---

Created with RIA-TV++ methodology based on analysis of 165+ AI product system prompts.
