<div align="center">
  <img src="https://fonts.gstatic.com/s/e/noto3demoji/latest/1fae0/512.png" alt="🫠" width="100" height="100">
  <h1>Google Emoji 3D 🎨</h1>
  <p>
    <a href="https://github.com/mrdarksidetm/Google-Emoji-3D"><img src="https://img.shields.io/badge/GitHub-Main-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub Main" /></a>
    <a href="https://codeberg.org/mrdarksidetm/Google-Emoji-3D"><img src="https://img.shields.io/badge/Codeberg-Mirror-2185d0?style=flat-square&logo=codeberg&logoColor=white" alt="Codeberg Mirror" /></a>
    <a href="https://gitlab.com/mrdarksidetm/Google-Emoji-3D"><img src="https://img.shields.io/badge/GitLab-Mirror-fc6d26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab Mirror" /></a>
  </p>
</div>

**Google Emoji 3D** transforms Google's official volumetric 3D emoji designs (introduced for upcoming Android 17 releases) into an installable, system-wide TrueType font (`.ttf`).

Just as Apple (iOS), Samsung, WhatsApp, and Facebook apply custom visual stylings over the standard Unicode character repertoire, Google Emoji 3D renders standard Unicode emoji characters using Google's volumetric 3D artwork.

All assets are fetched, categorized, and compiled entirely in **GitHub Actions cloud runners**, meaning **zero disk bloat or heavy RAM usage on local machines**.

<div align="center">
  <a href="https://github.com/mrdarksidetm/Google-Emoji-3D/releases/download/v1.1.1/GoogleEmoji3D.ttf/">
    <img src="https://raw.githubusercontent.com/mrdarksidetm/assests/d8774837b8c8658389ea37193a77a9a100414bc5/Images/badges/SVG%20-%20Version/Download-File%20Badge.svg" alt="Download file badge" width="200">
  </a>
</div>

## ✨ Key Features

- **3,900+ Volumetric 3D Emojis:** Covers all standard Unicode emojis, ZWJ sequences, skin tones, gender variants, flags, and keycaps.
- **Categorized Taxonomy:** Structured following the official Google Fonts Emoji hierarchy ([googlefonts.github.io/noto-emoji-files](https://googlefonts.github.io/noto-emoji-files/)):
  - Smileys & Emotion
  - People & Body
  - Animals & Nature
  - Food & Drink
  - Activity
  - Travel & Places
  - Objects
  - Symbols
  - Flags
- **Native Android & OpenType Compatibility:**
  - Native Android `CBDT`/`CBLC` Color Bitmap Data and Location tables preserving official `NotoColorEmoji` metrics.
  - Unicode `cmap` Format 12 (32-bit UCS-4) mapping all standard emoji codepoints.
  - OpenType `GSUB` Ligature Substitution (LookupType 4) for multi-codepoint ZWJ sequences.
- **Rootless Gboard & Instaprime Integration:** Works seamlessly with Instaprime and the **Custom Emoji Font (.ttf)** feature in [mrdarksidetm/Gboard-patches](https://github.com/mrdarksidetm/Gboard-patches) without requiring root, Magisk, or system partition modifications!

## 📂 Category Breakdown

All emojis in `Google Emoji 3D` are indexed with their original Unicode proposal metadata, CLDR names, and categories:

| Category | Emoji Count | Description | Sample Glyphs |
| :--- | :---: | :--- | :--- |
| **Smileys & Emotion** | 144 | Classic yellow faces, expressions, hearts, and emotions | 😀 😃 🥰 😂 🥳 🥺 💖 |
| **People & Body** | 2,427 | Gestures, professions, families, fantasy, and skin tone variants | 👍 🫶 👩‍💻 🏃‍♂️ 🧑‍🔬 🤹 |
| **Animals & Nature** | 160 | Mammals, birds, reptiles, sea creatures, plants, and weather | 🐶 🐱 🦁 🌸 🌲 🌊 ☀️ |
| **Food & Drink** | 131 | Fruits, vegetables, prepared meals, snacks, and beverages | 🍎 🍕 🍔 🍣 🍩 ☕ 🧃 |
| **Activity** | 85 | Sports, fitness, arts, games, and entertainment | ⚽ 🏀 🎾 🎮 🎨 🛹 🎸 |
| **Travel & Places** | 219 | Vehicles, architecture, maps, nature landscapes, and transport | 🚗 ✈️ 🚀 🏖️ 🗽 🏔️ 🚂 |
| **Objects** | 267 | Tools, electronic devices, books, clothing, and office supplies | 📱 💻 📷 💡 🔑 📦 🕶️ |
| **Symbols** | 274 | Geometric shapes, zodiac, arrows, multimedia controls, and badges | 💖 ⚡ 🔔 🛑 ➡️ 🔲 💯 |
| **Flags** | 281 | Regional indicators, national flags, and sub-division banners | 🇺🇸 🇮🇳 🇯🇵 🇬🇧 🇩🇪 🇫🇷 🏁 |

## 🚀 How to Use in Gboard

You can load `GoogleEmoji3D.ttf` directly into Gboard on any Android device using our custom Morphe patch:

1. **Download Font:** Grab `GoogleEmoji3D.ttf` from the [Latest Releases](https://github.com/mrdarksidetm/assests/latest).
2. **Open Gboard Settings:** Navigate to **Gboard Patches** > **Custom Emoji Font (.ttf)**.
3. **Select Font:**
   - Tap **Enable Custom Emoji Font**.
   - Tap **Select .ttf Font File** and pick `GoogleEmoji3D.ttf` from your device storage.
4. **Live Preview:** Check the in-app preview card to see the 3D glyphs immediately rendered.
5. **Type in 3D:** Open any text field — your Gboard keyboard now displays the 3D emoji set!

## ⚙️ Building via GitHub Actions

Because high-resolution PNGs take substantial bandwidth and memory, building is automated via GitHub Actions cloud runners:

1. Fork or push this repository to GitHub.
2. Go to **Actions** > **Build and Release Google Emoji 3D TTF**.
3. Click **Run workflow**:
   - Choose your desired resolution (`128px`, `160px`, etc.).
   - Set concurrency (`50`).
   - Click **Run workflow**.
4. The workflow will:
   - Fetch metadata from `googlefonts.github.io/noto-emoji-files`.
   - Download the 3D PNG assets in parallel across 50 concurrent streams.
   - Build `GoogleEmoji3D.ttf` with OpenType color tables.
   - Run verification tests.
   - Publish a new GitHub Release with the compiled font.

## 🛠️ Repository Architecture

```
Google-Emoji-3D/
├── .github/
│   └── workflows/
│       └── build-and-release.yml    # Automated cloud build & release workflow
├── data/
│   ├── categories_manifest.json     # Categorized taxonomy & subgroup index
│   └── emojis_metadata.json         # Full Unicode & proposal metadata catalog
├── scripts/
│   ├── fetch_metadata.py            # Extracts metadata from Google Fonts Emoji
│   ├── download_assets.py           # Parallel cloud asset fetcher
│   ├── build_font.py                # OpenType TTF color font compiler (sbix/cmap/GSUB)
│   └── verify_font.py               # Font validation and table health checker
├── requirements.txt                 # Python dependencies (fonttools, pillow, aiohttp)
├── LICENSE                          # SIL Open Font License 1.1 / Apache 2.0
└── README.md                        # Documentation & setup guide
```

## 📜 Credits & Attribution

- **Project Creator & Maintainer:** [@mrdarksidetm](https://github.com/mrdarksidetm) — Font compilation engine, GitHub Actions build system, categorization, and Gboard integration.
- **Original 3D Artwork & Assets:** [Google LLC](https://github.com/googlefonts/noto-emoji) — Designed by the Google Noto Emoji team.
- **Data Source:** [Google Fonts Noto Emoji Files](https://googlefonts.github.io/noto-emoji-files/).

## 🌐 Source Mirrors

- **Main (GitHub)**: [github.com/mrdarksidetm/Google-Emoji-3D](https://github.com/mrdarksidetm/Google-Emoji-3D)
- **Mirror (Codeberg)**: [codeberg.org/mrdarksidetm/Google-Emoji-3D](https://codeberg.org/mrdarksidetm/Google-Emoji-3D)
- **Mirror (GitLab)**: [gitlab.com/mrdarksidetm/Google-Emoji-3D](https://gitlab.com/mrdarksidetm/Google-Emoji-3D)

---

## ⚖️ License

The font code and compilation scripts are licensed under the **Apache License, Version 2.0**.
The underlying Google 3D Emoji designs and assets are licensed by Google under the **SIL Open Font License, Version 1.1**.

---

<div align="center">
<a href="https://github.com/mrdarksidetm/mrdarksidetm.github.io">
  <img src="https://raw.githubusercontent.com/mrdarksidetm/assests/981a029b9f59b8ed581bbee9be318c86da52dcca/Images/Codium/Codium%20Banner/SVG/Codium%20-%20Banner%20Black.svg" width="360"></a>
<br><br>
<sub>
<p>This repository is a part of `"Codeium"`. A part of Darkside Studio.
</p>
</sub>
<p><b><sub>© 2026 Abhijeet Yadav.  All rights reserved. All logos are Copyright Law </sub></b></p>
