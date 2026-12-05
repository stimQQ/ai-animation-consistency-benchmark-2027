# Reproducible Character Consistency Prompt Templates (2027)

Use these prompt templates to lock your cast before running image-to-video or reference-to-video models (Seedance 2.0/2.5, Kling 4.0, Gemini Omni, Wan 3.0).

## 1. Flat 2D Cel-Shaded Anime 3-View Turnaround Sheet

```text
Character turnaround reference sheet, full body, front view, side profile view, and back view aligned at identical height, flat neutral light-gray background, clean 2D anime cel-shading with crisp dark ink lineart, uniform flat studio lighting with no dramatic shadows, [CHARACTER AGE & SILHOUETTE], [2-3 DISTINCTIVE BOLD COLOR BLOCKS & OUTFIT ITEMS], consistent hairstyle and accessories across all three views, no text labels, no watermarks.
```

## 2. Stylized 3D Clay / Felt-Wool Stop-Motion Turnaround Sheet

```text
Stop-motion character model sheet, front view, side profile, and back view side by side at identical scale, handcrafted matte clay and wool-felt texture, soft even diffused studio lighting, plain light neutral background, [CHARACTER SPECIES/ROLE], [1 SIGNATURE ACCESSORY SUCH AS KNIT BEANIE OR SCARF], simple clean silhouette with bold color blocks, no dramatic shadows, no text.
```

## 3. 6-Expression Close-Up Reference Sheet

```text
2D anime character expression sheet on a plain white background, 6 consistent head-and-shoulders portraits arranged in a clean 2x3 grid of the exact same character from the reference image: neutral calm, bright smile, surprised wide eyes, determined angry frown, sad watery eyes, laughing joyfully. Crisp flat 2D cel-shading, identical hairstyle, eye color, and collar across all 6 panels, no text labels.
```

## Practical Consistency Checklist
1. **Bold color blocks > tiny patterns**: Avoid fine plaid, micro-stripes, or intricate lace that shimmer across video frames.
2. **Flat neutral lighting on sheets**: Heavy rim lighting on your reference sheet causes lighting conflicts when the character moves into indoor/night scenes.
3. **Upscale keyframes before animating**: Clean 2K inputs (e.g., via [Blubiu Anime Upscaler](https://blubiu.ai/anime-upscaler)) noticeably cut eye and finger distortion in 5–10s clips.
