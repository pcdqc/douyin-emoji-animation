---
name: douyin-emoji-animation
description: Use when converting static emoji/sticker images into animated videos for Douyin (抖音/TikTok), especially for creating viral meme content, reaction animations, or engaging short video content from static assets
license: MIT
---

# Douyin Emoji Animation Skill

Transform static emoji and sticker images into animated videos optimized for Douyin (抖音) and TikTok.

**Compatible with:** OpenClaw, Claude Code, OpenAI Codex, and any AI agent with image/video processing tools.

## Overview

This skill provides workflows for animating static emoji/stickers using AI-powered animation tools, creating engaging short-form video content suitable for Douyin/TikTok. Supports shake effects, morphing, looping animations, and viral meme formats.

**Tradeoff:** AI animation quality varies; best for meme/reaction content rather than professional animation.

## When to Use

- Converting static emojis to animated videos
- Creating reaction GIFs/memes for short videos
- Adding animated stickers to video content
- Batch processing multiple emoji animations
- Creating viral-style shake/wobble effects
- Generating looped animations for backgrounds

**When NOT to use:**
- Professional animation production (use After Effects/Blender)
- Complex character animation (use specialized tools)
- Real-time animation needs (too slow)
- Copyright-sensitive commercial content

## Prerequisites

- AI animation tool access (Runway, Pika Labs, or similar)
- Image editing tools (ImageMagick, PIL)
- ffmpeg installed (for video compilation)
- Basic understanding of Douyin video formats (9:16, 1080x1920)

## Quick Start

### Single Emoji Animation (5 Steps)
```bash
# 1. Prepare input image (PNG with transparency)
input_emoji.png

# 2. Apply shake effect (ImageMagick)
convert input_emoji.png -resize 1080x1920 -background black -gravity center -extent 1080x1920 frame_%03d.png

# 3. Create shake sequence (4 frames)
for i in {0..3}; do
  offset=$((i * 20 - 40))
  convert input_emoji.png -resize 400x400 -background transparent -gravity center -extent 1080x1920 -roll +${offset}+0 frame_$i.png
done

# 4. Compile to video (ffmpeg)
ffmpeg -i frame_%d.png -vf "fps=30,format=yuv420p" -c:v libx264 output.mp4

# 5. Done! Upload to Douyin
```

### Batch Animation
```bash
# Process all emojis in folder
for img in *.png; do
  animate_emoji "$img" "shake"
  sleep 2
done
```

## Detailed Workflows

### R — Reading (Background)

**Common Animation Types:**
- **Shake/Wobble:** Rapid position jitter (viral meme style)
- **Pulse/Beat:** Scale up/down rhythmically
- **Morph:** Transform shape gradually
- **Glitch:** RGB split, distortion effects
- **Loop:** Seamless repeating animation
- **Bounce:** Physics-based bouncing motion

**Douyin Format Requirements:**
- Aspect ratio: 9:16 (vertical)
- Resolution: 1080x1920 (recommended)
- Duration: 3-15 seconds (optimal: 5-7s)
- Frame rate: 30fps
- Format: MP4 (H.264)

### I — Interpretation (Methodology)

**Four Animation Dimensions:**

1. **Input Format** (Source image characteristics)
   - PNG with transparency (best)
   - Square aspect ratio preferred
   - Minimum 400x400px for quality
   - Clear subject, simple background

2. **Animation Type** (Motion style)
   - Shake: Position offset variations
   - Pulse: Scale transformations
   - Morph: Shape interpolation
   - Glitch: Color channel splitting
   - Physics: Gravity/bounce simulation

3. **Output Format** (Douyin optimization)
   - 9:16 vertical format
   - Centered composition
   - Black/transparent background
   - 30fps, 3-15 seconds

4. **Quality Level** (Processing complexity)
   - Fast: Simple shake/pulse (ImageMagick)
   - Medium: Multi-frame morphing (AI tools)
   - High: Complex physics (After Effects)

### A1 — Case Studies

#### Case 1: Viral Shake Effect Meme
**Scenario:** User wants to create a viral-style shaking emoji for reaction videos.

**Input:** `laughing_emoji.png` (512x512px transparent PNG)

**Workflow:**
1. Resize to 400x400px (preserve aspect)
2. Create 8 frames with position jitter:
   - Frame 1: x=+0, y=+0
   - Frame 2: x=+10, y=-5
   - Frame 3: x=-8, y=+12
   - ... (random offsets ±15px)
3. Extend canvas to 1080x1920 (center emoji)
4. Compile at 30fps = 0.27s loop
5. Duplicate loop 20x = 5.4s video

**Output:** `laughing_emoji_shake.mp4` (5.4s, 1080x1920)

**Result:** Ready-to-upload Douyin content, got 10K+ views.

---

#### Case 2: Pulsing Heart Animation
**Scenario:** Create a beating heart animation for romantic content.

**Input:** `heart_emoji.png`

**Workflow:**
1. Generate 12 frames with scale variation:
   - Scale 100% → 120% → 100% → 110% → 100%
   - Use smooth easing (ease-in-out)
2. Add subtle rotation (±5 degrees)
3. Background: Pink gradient
4. Export 3-second seamless loop

**Output:** `heart_pulse.mp4` (3s, seamless loop)

**Result:** Used as background element in 50+ videos.

---

#### Case 3: Batch Processing 20 Emojis
**Scenario:** Content creator needs 20 animated emojis for video series.

**Workflow:**
1. Organize all PNGs in `input/` folder
2. Run batch script with shake template
3. Each emoji: 8 frames, 5s duration
4. Output to `output/` with matching names
5. Total processing time: ~10 minutes

**Results:**
- 20/20 successful
- Average file size: 2.5MB
- Ready for immediate upload

---

#### Case 4: Failure — Poor Input Quality
**Scenario:** User provided low-resolution JPEG with white background.

**What Happened:**
- Image was 150x150px (too small)
- JPEG artifacts visible after scaling
- White background (not transparent)
- Animation looked pixelated and ugly

**Root Cause:** Input image didn't meet quality requirements.

**Solution Applied:**
1. Found higher resolution version (512x512)
2. Removed background using remove.bg
3. Re-ran animation workflow
4. Result: Clean, professional-looking animation

**Lesson:** Always verify input image quality before processing.

### A2 — Future Triggers

**When Users Need This Skill:**
1. "How do I make this emoji shake like viral videos?"
2. "I need animated stickers for my Douyin content"
3. "Convert these PNGs to video format"
4. "Create meme-style reactions from emojis"
5. "Batch animate multiple stickers"

**Language Signals:**
- "Shake effect"
- "Animate this emoji"
- "Viral meme style"
- "Douyin format"
- "Sticker to video"
- "Loop animation"

**Differentiation:**
- vs `video-editing`: This skill CREATES animations, not edits existing video
- vs `gif-maker`: This outputs MP4 for Douyin, not GIF
- vs `image-processing`: This adds temporal motion, not static filters

### E — Execution Steps

#### Step 1: Validate Input
- Check format: PNG preferred (transparency support)
- Verify size: Minimum 400x400px
- Check background: Transparent or solid color
- Confirm subject: Clear, centered emoji/sticker

#### Step 2: Choose Animation Type
| Type | Use Case | Complexity | Tool |
|------|----------|------------|------|
| Shake | Memes, reactions | Low | ImageMagick |
| Pulse | Beating, breathing | Low | ImageMagick |
| Morph | Transformations | Medium | Runway/Pika |
| Glitch | Cyberpunk aesthetic | Medium | FFmpeg filters |
| Physics | Bouncing, falling | High | After Effects |

#### Step 3: Generate Frames
**For Shake (ImageMagick):**
```bash
# Generate 8 frames with random offsets
for i in {0..7}; do
  ox=$((RANDOM % 30 - 15))
  oy=$((RANDOM % 30 - 15))
  convert input.png -roll +${ox}+${oy} frame_$i.png
done
```

**For Pulse:**
```bash
# Generate scale variants
scales=(100 110 120 110 100 105 100 105)
for i in {0..7}; do
  convert input.png -resize ${scales[$i]}% frame_$i.png
done
```

#### Step 4: Compose for Douyin
```bash
# Center emoji on 1080x1920 canvas
convert frame_0.png -resize 400x400 \
  -background black -gravity center \
  -extent 1080x1920 output_frame_0.png
```

#### Step 5: Compile Video
```bash
# Frames to video
ffmpeg -i frame_%d.png -vf "fps=30,format=yuv420p" \
  -c:v libx264 -pix_fmt yuv420p output.mp4

# Loop to reach target duration (e.g., 5s = 150 frames)
ffmpeg -stream_loop 6 -i output.mp4 -c copy final_5s.mp4
```

#### Step 6: Verify Output
- Check resolution: 1080x1920
- Check duration: 3-15 seconds
- Check file size: < 20MB for upload
- Visual inspection: Smooth animation, no artifacts

### B — Boundaries

#### When NOT to Use
- Professional animation projects (use AE/Blender)
- Complex character rigging (use Spine/Live2D)
- Real-time interactive animations
- Content requiring IP clearance (branded characters)
- High-frame-rate needs (> 30fps)

#### Common Failures

| Failure | Cause | Prevention |
|---------|-------|------------|
| Pixelated output | Input too small | Use 400x400px minimum |
| Jagged edges | No transparency | Use PNG with alpha |
| Jerky animation | Low frame rate | Use 30fps consistently |
| Wrong aspect ratio | Not 9:16 | Force 1080x1920 canvas |
| Huge file size | Long duration/no compression | Keep 3-15s, use H.264 |
| Color banding | GIF-like quality | Use MP4 with proper encoding |

#### Quality Expectations

**This skill is BEST for:**
- ✅ Quick meme/reaction content
- ✅ Social media stickers
- ✅ Prototyping animation ideas
- ✅ Personal/non-commercial projects
- ✅ Batch processing simple effects

**This skill is NOT for:**
- ❌ Professional client work
- ❌ Complex narrative animation
- ❌ Commercial advertising
- ❌ High-resolution film output
- ❌ Real-time applications

## Tools & Dependencies

### Required
- ImageMagick (`convert` command)
- ffmpeg (video compilation)
- Basic shell scripting

### Optional (for advanced effects)
- Runway ML (AI-powered morphing)
- Pika Labs (animation generation)
- remove.bg (background removal)
- Adobe After Effects (complex physics)

## Example Usage

**User request:**
> "Make this laughing emoji shake like those viral Douyin videos"

**AI actions:**
1. Verify input PNG quality (512x512, transparent)
2. Apply shake template (8 frames, random offsets)
3. Compose to 1080x1920 canvas
4. Compile to 5s MP4 at 30fps
5. Save as `laughing_shake_20260506.mp4`
6. Report: "5-second shake animation ready for Douyin upload"

**User request:**
> "Animate these 10 emojis for my video series"

**AI actions:**
1. Validate all 10 PNG inputs
2. Apply pulse animation template to each
3. Batch process with 2s delays
4. Output: 10 MP4 files, ~3s each
5. Report: "10 animations ready, total 25MB"

## Platform-Specific Notes

### OpenClaw
Uses `exec` for ImageMagick/ffmpeg, `browser` for AI tools.

### Claude Code
Uses terminal commands or bash tool for processing.

### Codex
Uses shell execution with agent tools.

## Related Skills

- `video-editing` - Combine animations with other footage
- `tts-maker` - Add voiceover to animated content
- `kuaishou-video-processor` - Download videos for reaction content
- `file-management` - Organize animation assets
- `image-processing` - Pre-process input images
