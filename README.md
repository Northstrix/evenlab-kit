# EvenLab Kit

> A zero-overhead, single-file toolkit built to streamline incorporating the **EvenLab** and **EvenLCh** perceptual color spaces into your projects.

> **Disclaimer:** EvenLab Kit is an independent project — not sponsored by, not endorsed by, and not affiliated with [@XorDev](https://x.com/XorDev) or [EvenLab](https://meetevenlab.vercel.app/).

> Made by [Maxim Bortnikov](https://maxim-bortnikov.netlify.app/)

> using [Google AI Studio](https://aistudio.google.com/)

---

## Overview

**EvenLab Kit** is a completely self-contained, single-file web application (`EvenLabKit.html`) designed for two purposes:

1. **Explore & Design Directly in the Browser:** Open `EvenLabKit.html` locally or on the web—no installation, bundler, or build step required. Pick colors across nine color spaces, derive harmonious palettes, verify WCAG contrast, and see side-by-side how **EvenLab / EvenLCh** behaves compared to traditional **Hex / HSL**.
2. **Instant Integration (Human or AI-Assisted):** Because the entire EvenLab 0.1 math engine, CSS rules, Culori/Color.js adapters, multi-space color picker, and harmonic palette logic live cleanly inside a single standalone file, you can extract the sections you need—or hand `EvenLabKit.html` directly to the AI coding assistant of your choice to integrate EvenLab/EvenLCh into your project.

---

## Functionality

### 1. Multi-Space Interactive Color Picker
* **9 Supported Color Spaces:** Edit and convert colors live across **EvenLCh**, **EvenLab**, **OKLCH**, **OKLab**, **HSL**, **HSV**, **RGB**, **CMYK**, and **HEX**.
* **Interactive Controls:** 2D Saturation/Value area, rainbow hue slider, live per-channel colored gradient sliders, floating-label numeric inputs, 15-step light/dark variation strip, preset swatches, and an eyedropper/copy workflow.
* **Live Contrast & CSS Output:** Real-time WCAG contrast badges (**On White** / **On Black** with `AA` / `AAA` / `XX` status) and copy-ready `evenlab.css` custom properties (`--l`, `--c`, `--h`, `var(--evenlch)`, `var(--evenlch-text)`).

### 2. Hex / HSL vs. EvenLab / EvenLCh Palette Harmonies
* **9 Harmony Modes:** Dynamically generates side-by-side comparisons from any chosen base color across **Analogous (±30°)**, **Triadic (±120°)**, **Complementary (+180°)**, **Split-Complementary (±150°)**, **Square Tetradic (90°)**, **Rectangular Tetradic (+60°/+180°/+240°)**, **Monochromatic / Shades & Tints (5 steps)**, **Compound**, and **Double Split**.
* **Multiple Inspection Views:**
  * **Live 504×2 Strip:** Stacked Top Row (Hex/HSL) vs. Bottom Row (EvenLab) pixel-strip preview with hover/click inspection.
  * **Swatch Cards:** Full coordinates (`EvenLab [L, a, b]`, `EvenLCh [L, C, h°]`, `HSL`) and WCAG contrast ratios against `#1A1A1A`.
  * **UI Stress Test:** Live filled buttons, outlined badges, and colored text links rendered on `#1A1A1A` to expose contrast failures in Hex/HSL vs. locked readability in EvenLab.
* **Interpolated Gradients:** Live comparison between default browser **sRGB Linear** blends (which dull in the middle) and **EvenLab** (`vivid: 0` straight perceptual steps and `vivid: 1` hue-arc blending).

### 3. Dynamic Perceptual Graphs & Hue Wheels
* **Perceptual Lightness (`L`) & WCAG Contrast Chart:** Plots all 48 swatches across Sections 1–7 with WCAG `3:1` UI and `4.5:1` AA threshold lines and interactive hover tooltips.
* **EvenLab `(a, b)` Opponent Plane & Gamut Slice:** Dynamically calculates and renders the sRGB gamut boundary at the selected base color's exact lightness (`L`), comparing Hex/HSL clipping and tint drift against EvenLab's `--ev-fit` compression.
* **Perceived EvenLCh Hue-Angle Wheel:** Plots geometric HSL angles against perceived EvenLCh hue angles to visualize hue-spacing skew.

### 4. Dynamic Mathematical Breakdown, Benchmarks & Accessibility
* **Live Plain-Text Explanation:** Automatically computes exact math explanations for whatever base color is selected—including RGB byte permutations, `evenlab.css` vs. `evenlab.js` `gamutMap()` deltas, contrast swings, hue-skew ratios, and Section 7 tint drift.
* **12-Hue White-Text Readability Proof:** Compares 12 hues at fixed HSL lightness vs. EvenLCh (`L = 0.49`) to demonstrate contrast-locked theming.
* **Color Space Guide & 11-Test Benchmarks:** Engineering comparison and benchmark table covering **EvenLab**, **Oklab**, **CIELAB**, **CAM16**, and **IPT**.
* **Color-Vision Deficiency Simulator:** Global mode switcher simulating **Full Color Vision**, **Protanopia** (Red-blind), **Deuteranopia** (Green-blind), and **Tritanopia** (Blue-blind) across every strip, swatch, gradient, chart, and table.
* **Sortable 48-Swatch Numeric Table:** Filter by mode or harmony section and sort by Lightness (`L`), Chroma (`C`), Hue (`h°`), Contrast, or `ΔE`.

### 5. Built-In Integration Blueprints & Standalone Export
* **Zero-JS CSS Blueprint (`evenlab-blueprint-css`):** Pure CSS `@property` implementation of `--evenlch` and `--evenlch-text` with Display P3 support.
* **Adapter Plugins (`evenlab-blueprint-adapters`):** Ready-to-use adapters for **Culori** and **Color.js**.
* **Self-Contained Pure JS Math & Picker Blueprints:** Modular code blocks for EvenLab 0.1 conversions, `gamutMap()`, `shades()`, `chartColors()`, harmonic palette generation, and multi-space picker geometry.
* **One-Click Download:** Includes a **Download `EvenLabKit.html`** button to save a clean, standalone copy locally.

---

## How to Use

1. **Run Locally or Online:** Download `EvenLabKit.html` and open it directly in any modern browser (Chrome, Edge, Firefox, or Safari).
2. **Experiment:** Select or enter any color in any supported color space and explore the generated harmonies, contrast checks, and graphs.
3. **Integrate into Your Project:** Copy the relevant blueprint blocks inside `EvenLabKit.html`, or attach/provide `EvenLabKit.html` to your AI coding assistant and ask it to integrate EvenLab / EvenLCh (or the color picker and harmony engine) into your codebase.

---

## Licenses & Attribution

[EvenLab Kit](https://github.com/Northstrix/evenlab-kit) by [Maxim Bortnikov](https://maxim-bortnikov.netlify.app/)

MIT License

Copyright (c) 2026 Maxim Bortnikov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[EvenLab/EvenLch](https://meetevenlab.vercel.app/) developed by [@XorDev](https://x.com/XorDev)

/* SPDX-License-Identifier: MIT. Copyright (c) 2026 The Evenlab authors */
/* Evenlab 0.1 in plain CSS. No JavaScript and no build step.
// Evenlab for Color.js (colorjs.io): adds the spaces 'evenlab', 'evenlch' and 'evenlab-mix'.
// Evenlab for culori (culorijs.org): adds the modes 'evenlab' and 'evenlch'.
// Evenlab 0.1: a perceptual color space. ES module, no dependencies.

MIT License

Copyright (c) 2026 The Evenlab authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[Namer UI](https://namer-ui.vercel.app/) by [Maxim Bortnikov](https://maxim-bortnikov.netlify.app/)

MIT License

Copyright (c) 2025 Maxim Bortnikov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[Color Picker](https://21st.dev/community/components/uplusion23/color-picker/color-picker-with-swatches-and-onchange) by [Trevor McIntire](https://21st.dev/community/uplusion23)

MIT License

Copyright (c) 2025 uplusion23 (via 21st.dev)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[vue-color-wheel](https://vue-color-wheel.vercel.app/) by [Robert Shaw](https://github.com/xiaoluoboding)

MIT License

Copyright (c) 2023 Robert Shaw

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[Chronicle Button](https://codepen.io/Haaguitos/pen/OJrVZdJ) by [Haaguitos](https://codepen.io/Haaguitos)

Copyright (c) 2026 by Haaguitos (https://codepen.io/Haaguitos/pen/OJrVZdJ)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


[react@18](https://unpkg.com/react@18/umd/react.production.min.js)

/**
 * @license React
 * react.production.min.js
 *
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */


[react-dom@18](https://unpkg.com/react-dom@18/umd/react-dom.production.min.js)

/**
 * @license React
 * react-dom.production.min.js
 *
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */


[Tailwind CSS](https://cdn.tailwindcss.com)

MIT License

Copyright (c) Tailwind Labs, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

/*!
 * fill-range <https://github.com/jonschlinkert/fill-range>
 *
 * Copyright (c) 2014-present, Jon Schlinkert.
 * Licensed under the MIT License.
 */
/*!
 * is-number <https://github.com/jonschlinkert/is-number>
 *
 * Copyright (c) 2014-present, Jon Schlinkert.
 * Released under the MIT License.
 */
/*!
 * to-regex-range <https://github.com/micromatch/to-regex-range>
 *
 * Copyright (c) 2015-present, Jon Schlinkert.
 * Released under the MIT License.
 */
/*! https://mths.be/cssesc v3.0.0 by @mathias */


[Google Gemini](https://gemini.google.com/)


[babel](https://unpkg.com/@babel/standalone/babel.min.js)

MIT License

Copyright (c) 2014-present Sebastian McKenzie and other contributors

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


[Motion](https://unpkg.com/framer-motion@10.16.4/dist/framer-motion.js)

The MIT License (MIT)

Copyright (c) 2024 [Motion](https://motion.dev/) B.V.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


[Chroma.js](https://cdnjs.cloudflare.com/ajax/libs/chroma-js/2.4.2/chroma.min.js)

/**
 * chroma.js - JavaScript library for color conversions
 *
 * Copyright (c) 2011-2019, Gregor Aisch
 * All rights reserved.
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions are met:
 *
 * 1. Redistributions of source code must retain the above copyright notice, this
 * list of conditions and the following disclaimer.
 *
 * 2. Redistributions in binary form must reproduce the above copyright notice,
 * this list of conditions and the following disclaimer in the documentation
 * and/or other materials provided with the distribution.
 *
 * 3. The name Gregor Aisch may not be used to endorse or promote products
 * derived from this software without specific prior written permission.
 *
 * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
 * AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
 * DISCLAIMED. IN NO EVENT SHALL GREGOR AISCH OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT,
 * INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING,
 * BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
 * DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY
 * OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
 * NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
 * EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
 *
 * -------------------------------------------------------
 *
 * chroma.js includes colors from colorbrewer2.org, which are released under
 * the following license:
 *
 * Copyright (c) 2002 Cynthia Brewer, Mark Harrower,
 * and The Pennsylvania State University.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND,
 * either express or implied. See the License for the specific
 * language governing permissions and limitations under the License.
 *
 * ------------------------------------------------------
 *
 * Named colors are taken from X11 Color Names.
 * http://www.w3.org/TR/css3-color/#svg-color
 *
 * @preserve
 */


[Radix Primitives](https://www.radix-ui.com/primitives)

MIT License

Copyright (c) 2022 WorkOS

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[AnimateIcons](https://animateicons.in/) by [Avijit Dey](https://github.com/Avijit07x/animateicons)

MIT License

Copyright (c) 2025 Avijit Dey

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[Toolcraft](https://github.com/pixel-point/toolcraft) by [Pixel Point](https://github.com/pixel-point)

MIT License

Copyright (c) 2026 Pixel Point

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


[View transitions - Demo](https://codepen.io/stefanjudis/pen/ByBbNGQ) by [Stefan Judis](https://codepen.io/stefanjudis)

Copyright (c) 2026 by Stefan Judis (https://codepen.io/stefanjudis/pen/ByBbNGQ)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## Modification & Redistribution

You may freely incorporate the code of the EvenLab Kit into your project as long as you preserve the content of the **Licenses & Attribution** section.

---

## Legal Notice & Nominative Fair Use

The names “EvenLab” and “EvenLCh” (as well as references to external color spaces and software libraries including OKLab, OKLCH, CIELAB, CAM16, IPT, Culori, Color.js, and Google AI Studio) are used strictly for nominative, descriptive, educational, and technical compatibility identification purposes only — specifically to identify the open-source MIT-licensed perceptual color space specification created by its original authors. All third-party names, marks, and trademarks remain the property of their respective owners, and no endorsement, partnership, sponsorship, or official status is claimed or implied. EvenLab Kit and all accompanying calculations, color conversions, contrast figures, and documentation are provided “AS IS”, without warranty of any kind (express or implied, including without limitation warranties of merchantability, fitness for a particular purpose, color/WCAG accuracy, or non-infringement). In no event shall the project author or contributors be liable for any direct, indirect, incidental, special, consequential, or other damages or liability whatsoever arising out of or in connection with the use of, reliance upon, or inability to use this software, its outputs, or the EvenLab/EvenLCh name.
