<div align="center">

# XXD Panel 414｜Picture-Diary Lines

**Keeps the photo above and draws its subject and action as a monochrome picture diary below.**

<a href="README.md">简体中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 414 · 01 · Baker kneading dough"><br><sub>01 · Baker kneading dough</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 414 · 02 · Cyclist on a street"><br><sub>02 · Cyclist on a street</sub></td>
  </tr>
</table>

<p align="center"><sub>Top: the original photo. Bottom: the same photo in this style.</sub></p>

## What it is

A Skill for AI agents such as Claude Code and Codex. Give it a photo and it paints a finished PNG following the original Panel 414 prompt.

- **What it looks like:** The upper half keeps the photograph's true look. Below, even, slightly wavering black marker lines simplify the subject and action into naive round-headed, round-bodied forms on pure white, with small solid fills and floating comic marks; forms are outlined and left open inside. A hand-drawn frame, ruled lines, lettering and picture share one pen, with the subject centred in balanced side-by-side forms. The page carries a date and weather line above and a plain diary sentence about a concrete object or action below, with narrow margins.
- **Keywords:** Monochrome line drawing · Rounded naive figures · Wavering marker outlines · Hand-drawn diary frame · Date, weather and diary line
- **What you can make:** A top–bottom comparison (photo above, design below), a left–right comparison, the design alone, or a wallpaper set for phone, tablet, desktop and watch. Pick several at once, at any ratio or exact pixel size.
- **What it is not:** Not a filter and not a template: every image is redrawn from your photo, and each photo is its own job.

## Get started in three steps

**1. Install.** Works with Claude Code, Codex and other agents that support Skills:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-414 --skill xxd-panel-414
```

Then restart your agent session. You can also `git clone` this repository and link the folder to `~/.claude/skills/xxd-panel-414` or `~/.codex/skills/xxd-panel-414`.

**2. Make sure your agent can generate images.** This Skill has no image model of its own; it uses your agent's image generation, preferably GPT Image 2.

- Codex works as is when its built-in image generation is on.
- Claude Code and other agents without built-in image generation need an OpenAI-compatible image API. It takes about five minutes: see [Setting up image generation](#setting-up-image-generation).

Not sure? Just try it. If images can't be generated, the Skill stops and tells you before doing any work.

**3. Send a photo and say one sentence:**

> Use xxd-panel-414 to turn this photo into a 3:4 top–bottom poster with an English title.

If your request is complete, it starts right away; anything you left out (layout, ratio, text) it asks about, usually in one or two questions. Results are PNGs in a new folder under `~/Desktop/xxd/xxd-panel-414/`.

## Which photos work best

**Works well**

- A person doing a clear action: kneading dough, blowing bubbles, dancing
- Distinct animals, flowers or food: a dog looking up, a sunflower, a fruit bowl
- Everyday scenes with an easy-to-read subject and action: cycling, sailing, cooking

**Not a good fit**

- Crowded scenes with many subjects or complex interactions
- Requests to preserve photo colour, detail or realistic texture
- Requests for coloured filled forms, complex shading or a frameless layout

## Samples

Each image below is a finished result this Skill made from one photo. The top–bottom and left–right sets use different photos.

### Top–bottom: photo above, design below

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 414 · 01 · Baker kneading dough"><br><sub>01 · Baker kneading dough</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 414 · 02 · Cyclist on a street"><br><sub>02 · Cyclist on a street</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 414 · 03 · Dog looking up"><br><sub>03 · Dog looking up</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 414 · 04 · Sailboat on a lake"><br><sub>04 · Sailboat on a lake</sub></td>
  </tr>
</table>

<details>
<summary>Show 15 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 414 · 05 · Summer fruit plate"><br><sub>05 · Summer fruit plate</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 414 · 06 · Woman blowing bubbles"><br><sub>06 · Woman blowing bubbles</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 414 · 07 · Dancer in a field"><br><sub>07 · Dancer in a field</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 414 · 08 · Sunflowers in a field"><br><sub>08 · Sunflowers in a field</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 414 · 09 · Watering can with flowers"><br><sub>09 · Watering can with flowers</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 414 · 10 · Freshly baked bread"><br><sub>10 · Freshly baked bread</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 414 · 11 · Cat by the window"><br><sub>11 · Cat by the window</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 414 · 12 · Cabin in the woods"><br><sub>12 · Cabin in the woods</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 414 · 13 · Colorful kites"><br><sub>13 · Colorful kites</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 414 · 14 · Waves on the shore"><br><sub>14 · Waves on the shore</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 414 · 15 · Kayak on the water"><br><sub>15 · Kayak on the water</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 414 · 16 · Hands holding coffee"><br><sub>16 · Hands holding coffee</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 414 · 17 · Sheets drying outdoors"><br><sub>17 · Sheets drying outdoors</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 414 · 18 · Footprints in snow"><br><sub>18 · Footprints in snow</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 414 · 19 · Bicycle by a house"><br><sub>19 · Bicycle by a house</sub></td>
  </tr>
</table>

</details>

### Left–right: photo left, design right

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 414 · 20 · Hands kneading dough"><br><sub>20 · Hands kneading dough</sub></td>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 414 · 21 · Cyclist in the city"><br><sub>21 · Cyclist in the city</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 414 · 22 · Puppy in the grass"><br><sub>22 · Puppy in the grass</sub></td>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 414 · 23 · Kayaker on a lake"><br><sub>23 · Kayaker on a lake</sub></td>
  </tr>
</table>

<details>
<summary>Show 16 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 414 · 24 · Berry salad"><br><sub>24 · Berry salad</sub></td>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 414 · 25 · Puppy in the grass"><br><sub>25 · Puppy in the grass</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 414 · 26 · Sailboat with white sails"><br><sub>26 · Sailboat with white sails</sub></td>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 414 · 27 · Berry salad"><br><sub>27 · Berry salad</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 414 · 28 · Woman blowing bubble gum"><br><sub>28 · Woman blowing bubble gum</sub></td>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 414 · 29 · Dancing in a field"><br><sub>29 · Dancing in a field</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 414 · 30 · Toast in the kitchen"><br><sub>30 · Toast in the kitchen</sub></td>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 414 · 31 · Napping cat"><br><sub>31 · Napping cat</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 414 · 32 · Cabin among the trees"><br><sub>32 · Cabin among the trees</sub></td>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 414 · 33 · Kite in the breeze"><br><sub>33 · Kite in the breeze</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 414 · 34 · Waves on the beach"><br><sub>34 · Waves on the beach</sub></td>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 414 · 35 · Kayaking on calm water"><br><sub>35 · Kayaking on calm water</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 414 · 36 · Hands holding hot tea"><br><sub>36 · Hands holding hot tea</sub></td>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 414 · 37 · Sheets blowing in the wind"><br><sub>37 · Sheets blowing in the wind</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 414 · 38 · Footprints in the snow"><br><sub>38 · Footprints in the snow</sub></td>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 414 · 39 · Bicycle by a brick wall"><br><sub>39 · Bicycle by a brick wall</sub></td>
  </tr>
</table>

</details>

## Just say it

No parameters to memorise. Say what you want:

| You want | Say |
|---|---|
| Top–bottom comparison | Make a 3:4 top–bottom comparison |
| Left–right comparison | Make a 16:9 left–right comparison, photo on the left |
| Design only | Just the design, no photo, 9:16 portrait |
| A wallpaper set | Make matching wallpapers for phone, tablet, desktop and watch |
| Several ratios | Make this one at 1:1, 3:4 and 16:9 |
| Your own text | Use the title “Let the wind pass through” exactly as written |
| No text | No text at all |
| Text language | Write the text in Japanese |
| A whole folder | Turn every photo in this folder into a top–bottom comparison |
| Same as last time | Use my settings from last time |

Prefer the command line? The flags map one to one:

```text
/xxd-panel-414 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale en-US
/xxd-panel-414 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-414 ./photos --mode left-right --size 16:9 --text prompt --locale ja-JP
```

All flags are listed under [Parameters](#parameters).

## FAQ

**Does the original photo have to appear?** No. Ask for “design only” or a wallpaper set and the whole canvas is design.

**Who writes the text?** By default the image model writes it from your photo; you only choose the language. Give your own words and they are used exactly; or ask for no text. Anything that looks factual (places, dates, numbers) comes only from you or from what is visible in the photo, never invented.

**What if I don't like the result?** Say “one more”. It redraws from the original photo instead of editing the last result, so every attempt is different.

**Do photos in a batch mix together?** No. Each photo is generated on its own and never borrows another photo's colours, text or layout. Settings are asked once for the whole batch.

**Where do my photos go?** Only to the image model your agent uses. The Skill uploads nothing elsewhere and never prints endpoints or keys.

**How does this relate to other Panels?** XXD Panels are a family of styles, one per number, fully independent; install only the ones you like. To have AI recommend a style for a photo, or compare several at once, use the catalog [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all).

## Original prompt

This style is defined entirely by Xiaoxiaodong's [original prompt](references/original-prompt/zh-CN.md) (in Chinese). The Skill only appends the layout, size and text settings you choose; it never summarises, translates or rewrites the prompt.

Reading translations (for reading only; never sent to the image model): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## Setting up image generation

You need an OpenAI-compatible API that serves `gpt-image-2` (or a compatible model) and its API key. This creates a separate config and leaves your Codex settings alone:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # or your compatible endpoint
env_key = "XXD_IMAGE_API_KEY"
EOF

# add to ~/.zshrc or ~/.bashrc so your agent can read them
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=your-key' >> ~/.zshrc
```

Reopen your terminal and agent, then check once from this Skill's folder:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true` means it works. The check only reports readiness; it never prints the endpoint or key. If your Codex already generates images through a compatible API, skip this step.

## Parameters

| Flag | Values |
|---|---|
| `--mode` | `top-bottom` · `left-right` · `design-only` · `wallpaper-pack` (phone, tablet, desktop, watch); combine freely |
| `--size` | `auto` recommended · `source` match the photo · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · exact pixels such as `2160x3840`; combine freely |
| `--text` | `prompt` written from the photo · `exact` your words (with `--copy "…"`) · `none` no text |
| `--locale` | text language, e.g. `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` a matching set · `independent` four separate designs |
| `--wallpaper-size` | device pixels, e.g. `phone=1440x3200,desktop=3840x2160` |
| `--out` | another output root (default `~/Desktop/xxd/xxd-panel-414/`) |
| `--prefs` | `last` reuse · `edit` start from last time · `new` choose again · `off` don't remember this time · `clear` forget |

- With every value given, nothing is asked; otherwise only the missing values are. Pass a folder instead of `photo.jpg` to batch.
- Combinations are generated one by one: 2 modes × 3 sizes = 6 images, each composed for its own canvas rather than cropped.
- Comparisons are exactly 50:50. Usually the model paints only the design half and a script places the untouched photo beside it, so the split is centred and the photo is unchanged.
- Files are named like `source-001-street-top-bottom-3x4-1152x1536.png`, all in one flat task folder.
- Only layout, size, text mode and language are remembered, never photos, copy or keys.

<!-- xxd-readme-ads:start -->
## About XXD

XXD is Xiaoxiaodong's abbreviated brand name. This project is created and maintained by [@xiaoxiaodong01](https://x.com/xiaoxiaodong01).

## Xiaoxiaodong multi-platform membership · CNY 699/year

> **Advertising disclosure:** The QR code, membership, and paid-service links below are XXD promotional information. Scanning or purchasing is entirely optional and does not affect access to this project.

One annual membership unlocks three benefits together: **Knowledge Planet + the XXD Member Prompt Library + membership for all General Skills**. They are included in one membership; no separate purchase is required.

<!-- xxd-panel-command-system:start -->

### How the Skills work together

| Level | Included | What it does |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | Detects available numbered Skills, recommends them by image, theme, or use, and organizes multi-style and batch tasks. |
| **Soldier** | `xxd-panel-NNN` | Each numbered Skill follows its own original brief and aesthetic to complete the specific task assigned by the General. |

<!-- xxd-panel-command-system:end -->

### What you receive

1. **One-to-one WeChat AI learning and project support**
   Add Xiaoxiaodong on WeChat via the QR code below to discuss AI learning, tools, and real projects one to one, with practical guidance and answers. Representative questions may be organized into member resources.
2. **A growing member prompt library**
   The [XXD Member Prompt Library](https://vip.xiaoxiaodong.ai/) currently contains about 140,000 prompts and keeps growing.
3. **All General Skills and usage support**
   One membership covers every General Skill, with usage guidance and Q&A when you need help.
4. **Priority for high-need requests**
   Frequently requested, high-need prompts and Skills are reviewed and developed first where appropriate.

### How to join

- [Activate membership on the member website](https://vip.xiaoxiaodong.ai/).
- Or scan the QR code below to add Xiaoxiaodong on WeChat for one-to-one activation support.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Contact Xiaoxiaodong" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## License

**Free for noncommercial use; commercial use needs separate permission.** This project (Skill, original prompts, scripts and documentation) is licensed under [PolyForm Noncommercial 1.0.0](LICENSE). The source is public, but it is not open source as the OSI defines it.

- **Free:** personal study and hobby work; making images from your own photos to keep or share on your personal accounts (not ads, sponsored posts or product promotion); noncommercial changes and redistribution with the LICENSE included.
- **Commercial use by individuals needs permission:** paid client work, ads and product promotion, small-batch merchandise, paid courses or communities. Usually granted, as the author confirms in writing.
- **Organisations must sign an agreement:** any commercial use by a company, studio, MCN or brand, internal use included, and any integration into an app, website, SaaS or API.
- **Not licensed:** reselling, renaming or repackaging the Skills, prompts or samples.
- The Xiaoxiaodong membership does not include a commercial licence. The original photos in the samples belong to their photographers and are shown for demonstration only.

To apply, add Xiaoxiaodong on WeChat and write "commercial licence". Full terms and the QR code: [Commercial licensing](COMMERCIAL.md).
