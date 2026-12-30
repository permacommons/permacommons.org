# Third-Party Licenses

This document lists all third-party assets used in the Permacommons website and their respective licenses.

## Build Tools

These packages run during development and builds; they are not shipped as browser JavaScript.
Their transitive dependency versions are recorded in `package-lock.json`, with license
texts included in the installed packages.

### Eleventy
- **Source**: https://github.com/11ty/eleventy
- **Package**: `@11ty/eleventy`, version 3.1.6
- **License**: MIT
- **License URL**: https://github.com/11ty/eleventy/blob/v3.1.6/LICENSE
- **Usage**: Static site generation

### Eleventy RSS Plugin
- **Source**: https://github.com/11ty/eleventy-plugin-rss
- **Package**: `@11ty/eleventy-plugin-rss`, version 3.0.0
- **License**: MIT
- **License URL**: https://github.com/11ty/eleventy-plugin-rss/blob/v3.0.0/LICENSE
- **Usage**: Atom feed date filters and HTML URL transforms

## Fonts

### Inter Font Family
- **Source**: Google Fonts (https://fonts.google.com/specimen/Inter)
- **Original URL**: https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap
- **License**: SIL Open Font License 1.1
- **License URL**: https://scripts.sil.org/OFL
- **Local Files**:
  - `src/fonts/inter-300.ttf` (Light)
  - `src/fonts/inter-400.ttf` (Regular)
  - `src/fonts/inter-500.ttf` (Medium)
  - `src/fonts/inter-600.ttf` (SemiBold)
  - `src/fonts/inter-700.ttf` (Bold)
- **Usage**: Primary font family for the website
- **Downloaded**: 2025-07-17 for privacy compliance (avoiding external CDN dependencies)

The Inter font is licensed under the SIL Open Font License, Version 1.1. The full license text is available at: https://scripts.sil.org/OFL

### Source Serif 4
- **Source**: Adobe Fonts / Fontsource (https://github.com/adobe-fonts/source-serif, packaged via https://fontsource.org/fonts/source-serif-4)
- **License**: SIL Open Font License 1.1
- **License URL**: https://scripts.sil.org/OFL (full text in `src/fonts/source-serif-4-LICENSE.txt`)
- **Local Files**:
  - `src/fonts/source-serif-4-latin-400-normal.woff2` (Regular)
  - `src/fonts/source-serif-4-latin-400-italic.woff2` (Italic)
  - `src/fonts/source-serif-4-latin-600-normal.woff2` (SemiBold)
  - `src/fonts/source-serif-4-latin-700-normal.woff2` (Bold)
- **Usage**: Display/heading font family and editorial accents
- **Downloaded**: 2026-07-07 for privacy compliance (avoiding external CDN dependencies)

Copyright 2014-2024 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.

## Icons

### Font Awesome Free
- **Source**: Fonticons, Inc. (https://fontawesome.com)
- **Version**: 6.7.2
- **License**: Multiple licenses (see details below)
- **License URL**: https://fontawesome.com/license/free
- **Local Files**: 
  - `src/icons/fontawesome-free-6.7.2-web/css/` (CSS files)
  - `src/icons/fontawesome-free-6.7.2-web/webfonts/` (Web font files)
- **Usage**: Social media icons (GitHub, Bluesky, Email, RSS)
- **Downloaded**: 2025-07-18

Font Awesome Free uses multiple licenses:
- **Icons**: CC BY 4.0 License (https://creativecommons.org/licenses/by/4.0/)
- **Fonts**: SIL OFL 1.1 License (same as Inter font above)
- **Code**: MIT License (https://opensource.org/licenses/MIT)

Copyright (c) 2024 Fonticons, Inc. All brand icons are trademarks of their respective owners.

## Project Videos

### Chabeau Trailer
- **Source**: Recorded with Chabeau 0.8.0, using the [trailer tooling](https://github.com/permacommons/chabeau/tree/main/trailer) in its repository
- **Local Files**:
  - `src/videos/chabeau-0.8.0/chabeau-trailer.mp4` (narrated film)
  - `src/videos/chabeau-0.8.0/chabeau-trailer.vtt` (its subtitles)
  - `src/videos/chabeau-0.8.0/chabeau-loop.webp` (animation without sound)
  - `src/videos/chabeau-0.8.0/chabeau-still.webp` (a frame of the animation, for visitors who prefer reduced motion)
- **License**: CC0-1.0, as provided by this repository's `LICENSE`
- **Voice**: Synthetic, generated with [Fish Audio](https://fish.audio)
- **Usage**: Animation and trailer in the home page's project section
