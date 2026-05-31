---
name: wechat-public-account-layout
description: Use when the user has a finalized Chinese article and wants a WeChat Official Account/微信公众号 reading layout, copy-ready publish draft, simple quote highlights, visual spacing, dividers, image placements, captions, or article-matched illustrations without changing the article's wording.
---

# WeChat Public Account Layout

## Overview

Turn a finalized article into a WeChat Official Account reading draft. The article text is the source of truth: preserve wording, order, claims, and tone; only add layout, emphasis, image positions, captions, and a copy-ready publishing artifact.

## Use Cases

Use this skill for requests like:
- "帮我把这篇文章排成公众号格式"
- "不改内容，只做公众号排版/留白/重点句"
- "根据文章内容配几张图，适合公众号阅读"
- "做一版可以直接复制到微信公众号后台的稿子"
- "加一些简单金句、分隔、图注"

Do not use for rewriting, polishing, expansion, title libraries, content repurposing, or marketing conversion unless the user also asks for those.

## Hard Rules

- Do not change article content. Do not rewrite sentences, add arguments, delete sections, soften claims, or invent examples.
- Fix only obvious typos when the user explicitly allows correction; otherwise leave wording unchanged.
- Highlights must quote existing text or very short existing sentence fragments.
- Captions may be newly written, but must not add new facts or imply events not in the article.
- Image choices should support the article mood, not overpower it. Prefer quiet editorial photos, landscapes, flowers, interiors, windows, streets, skies, books, tea, or other low-drama imagery unless the article calls for something else.
- Avoid bloody, sensational, medical, or overly literal images for vulnerable personal essays.
- The final artifact must be copy-ready for WeChat: use inline styles on each element, not only a `<style>` block.

## Workflow

1. Identify the article's emotional arc and 3-5 natural breakpoints.
2. Choose 2-4 existing sentences as simple quote/highlight blocks. Keep them sparse.
3. Plan 3-4 image placements:
   - after the opening scene
   - after a turn in the argument
   - before or after the strongest insight
   - near the ending if the piece needs softness
4. Generate or select images when needed:
   - If the user asks for new matching images, use the `imagegen` skill/tool.
   - Generate one distinct prompt per image instead of asking for generic variants.
   - Save final image files into the current workspace, usually `wechat-assets/`.
5. Create a copy-ready HTML file in the workspace:
   - Prefer `wechat_article_copy_ready.html` or a descriptive sibling name.
   - Include a short instruction box outside the copy area.
   - Put the article inside a clearly marked `contenteditable="true"` copy area.
   - Use inline `style` attributes for title, paragraphs, images, captions, highlights, dividers, and ending blocks.
   - Use relative image paths if the HTML and images are delivered together.
6. Tell the user exactly where to copy from and where the image files are.

## Layout Guidelines

Use a restrained editorial style:
- Body font: 15-16px, line-height about 1.9-2.1.
- Paragraph margin: 18-24px.
- Background: warm off-white or plain white.
- Accent: one muted color for quote blocks and dividers.
- Cards/blocks: only for highlights or final quoted ending; do not over-box the whole article.
- Dividers: use one small centered line or light symbol between major sections.
- Captions: 12-13px, muted color, centered or softly aligned.

For copy-ready WeChat HTML, avoid relying on:
- external CSS files
- class-only styling
- page-level `<style>` as the only source of formatting
- JavaScript copy buttons as the only workflow
- local images without also giving the user the file paths for manual upload

## Image Prompt Pattern

When generating article-matched images, write prompts like:

```text
A quiet realistic editorial photograph for a WeChat public account essay about [theme].
Scene: [specific low-drama visual].
Mood: [calm / reflective / warm / restrained / hopeful].
No people unless requested, no text, no watermark, no sensational imagery.
Vertical 4:5 composition, high resolution.
```

For personal essays about solitude, help, grief, burnout, recovery, freedom, or relationships, prefer metaphorical images over literal reenactments.

## Final Response Checklist

Before finishing, verify:
- The article wording was not changed except explicitly approved corrections.
- The HTML exists and is copy-ready with inline styles.
- Image files exist in the workspace if generated or selected.
- The user has clear copy instructions.

Final answer should include:
- link to the copy-ready HTML file
- link to the image folder or individual image files
- one-sentence usage instruction
