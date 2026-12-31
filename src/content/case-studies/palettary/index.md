---
# ─── Meta (shown in the hero + snapshot bar) ───────────────────────────
title: "Palettary"
slug: palettary-case-study   # not "palettary": GitHub serves the tool repo at that path
draft: false
order: 3
disciplines:
  - Product Design
  - Design Systems
  - Front-end
  - Brand
role: Designer & Developer
client: Self-initiated
timeline: 2026–present
tools:
  - Figma
  - Illustrator
  - Rive
  - Vanilla JS
platform: Web · Figma · CLI
liveUrl: "https://www.palettary.com"
liveLabel: "Visit palettary.com"
summary: >
  Palettary is a toolset I built for the friction I kept hitting in my own Figma work.
  It started as one page of color palettes and grew into *five browser tools*, a
  *Figma component library*, and a *published CLI*. I designed, built, and shipped all
  of it solo, with no accounts and no subscriptions.
quote: "I did a good job."
quoteBy: "Tim Pevey, Product Design | UI/UX Design"
quoteEmoji: "🥳"
card: ./assets/palettary-screenshot.webp
hero: ./assets/palettary-hero-img.webp
tagline: "A designer's toolset, built by the designer who needed it"
metaTitle: "Palettary Case Study | Tim Pevey, Product Designer"   # browser tab, search results and link previews
metaDescription: "How fixing my own Figma friction grew into Palettary: five free browser tools, a Figma library, and a published CLI."

# ─── Body blocks ───────────────────────────────────────────────────────
blocks:
  # ══════════════ 01 — THE PRODUCT ══════════════
  - type: section
    number: "01"
    heading: "The Product"
    problem: >
      Most of what a working designer needs day to day is small, repetitive, and
      somehow still behind a login. I wanted tools that run in the browser, need no
      account, cost nothing, and do one job completely.

  - type: subsection
    number: "01a"
    heading: "One shell, five tools"
    body: >
      Palettary meets designers where the work already happens. Five tools live in the
      browser, the Handoff Toolset lives in Figma, and Rosette runs from the command
      line. The browser tools share one nav, one base stylesheet, and one layout of
      controls beside a live preview. To add a tool, I add a page. That shared shell
      is what makes five unrelated utilities feel like one product.

  - type: gallery
    heading: "The five web tools"
    enlarge: true
    body: >
      Color Primitives, Thumbnail Generator, Halftone SVG, Device Mockup, and QR
      Generator. Same shell, same controls-and-preview rhythm, five different jobs.
    items:
      - media: ./assets/palettary-palettes-tool.webp
        label: "Color Primitives"
        body: "Curated palettes, exportable straight into Figma variables."
      - media: ./assets/palettary-thumbnail-tool.webp
        label: "Thumbnail Generator"
        body: "Figma file covers with status, type, and platform built in."
      - media: ./assets/palettary-halftone-tool.webp
        label: "Halftone SVG"
        body: "Any image to a scalable vector halftone, live-previewed."
      - media: ./assets/palettary-mockup-tool.webp
        label: "Device Mockup"
        body: "Your screenshot on a 3D device model, ready to download."
      - media: ./assets/palettary-qrcode-tool.webp
        label: "QR Generator"
        body: "Vector QR codes with no redirect, no expiry, no tracking."

  - type: subsection
    number: "01b"
    heading: "Identity"
    body: >
      Palettary is about creativity. I wanted the brand to feel warm
      and familiar, like a paint store's sample cards. The hero animation carries the same idea: a fan of swatch cards
      feeds the app, and the app feeds Figma.

  - type: image
    heading: "Wordmark"
    mediaTitle: true
    media: ./assets/palettary-wordmark-logo.svg
    alt: "The Palettary wordmark: a stacked-swatch logomark beside the name in a green serif."
    background: "#ffffff"     # same white mat and grey box as the hero below
    padding: "3.5rem clamp(1.5rem, 16%, 8rem)"   # side padding sizes the logo; mat stays full width
    radius: true
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  - type: image
    heading: "Animated hero"
    mediaTitle: true
    media: ./assets/palettary-hero.riv
    riveProps:
      stateMachines: "State Machine"
    alt: "A fan of color swatch cards labeled with hex codes flows into a browser window and phone showing Palettary's palettes. Below them, an arrow leads from the Palettary logomark to the Figma logo."
    background: "#ffffff"     # white mat: the artboard is designed on white
    radius: true
    enlarge: true             # click to play it big, from the start
    hint: right               # the "click me" mark, as on the HG hero
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  # ══════════════ 02 — COLOR PRIMITIVES ══════════════
  - type: section
    number: "02"
    heading: "Color Primitives"
    problem: >
      Building a full set of color primitives is a slog. There are a dozen hues, each
      with a full tonal ramp, and all of it has to be named consistently before a
      single screen gets designed. Nobody enjoys doing it twice.

  - type: subsection
    number: "02a"
    heading: "Primitives first"
    body: >
      A primitive says what a color *is*: `blue-600` is `#2563EB`. A semantic token
      says what it is *for*: `color-link-default` points at `blue-600`. Palettary
      ships the first layer so you can spend your time on the second, where the design
      decisions live.

  - type: image
    heading: "Primitive → semantic"
    mediaTitle: true
    media: ./assets/primitive-semantic-diagram.svg
    alt: "Four color primitives, blue-600, blue-700, neutral-900, and neutral-0, each pointing to the semantic tokens that use them. color-link-default and color-button-primary both point at blue-600."
    enlarge: true
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  - type: subsection
    number: "02b"
    heading: "Designed for the destination"
    body: >
      I shaped the palette files around Figma's variable importer. Hues are grouped,
      steps are named on a fixed scale, and preview colors are declared separately.
      One file and one import give you primitives that are ready to alias. The same
      data exports to CSS or plain text for anyone working outside Figma.

  - type: image
    heading: "Imported as Figma variables"
    mediaTitle: true
    media: ./assets/figma-variables.webp
    alt: "The Figma Variables panel after importing a Palettary palette, with the color primitives listed by hue and step."
    shadow: true

  # ══════════════ 03 — THUMBNAIL GENERATOR ══════════════
  - type: section
    number: "03"
    heading: "Thumbnail Generator"
    problem: >
      Figma's file browser quickly turns into a wall of identical grey rectangles.
      Thumbnails fix that, but making one by hand for each file is the kind of chore
      that gets skipped.

  - type: subsection
    number: "03a"
    heading: "Status, type, and platform as a system"
    body: >
      The generator treats status, file type, and platform as a small system, so a set
      of covers can be read at a glance. It exports vector SVG as well as PNG, which
      keeps the cover crisp and editable in Figma.

  - type: image
    heading: "Thumbnail variations"
    mediaTitle: true
    media: ./assets/figthumb-matrix.webp
    alt: "Six generated thumbnails in a grid. Each has a gradient header, a file name, a project type, platform icons, and a status badge: Completed, In Progress, Ready For Dev, Review, Paused, or Deprecated."
    enlarge: true
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  # ══════════════ 04 — HANDOFF TOOLSET ══════════════
  - type: section
    number: "04"
    heading: "Handoff Toolset"
    problem: >
      Figma will tell a developer that a gap is 16px. It won't tell them *why*, or
      which token that 16 came from.

  - type: subsection
    number: "04a"
    heading: "Annotation as components"
    body: >
      The Handoff Toolset is a published Figma Community library for annotating
      designs. It has resizable measurement bars in both orientations, callouts with a
      full set of pointer types, and a token chip that shows the token's name in place
      of a raw value.

  - type: image
    heading: "The components in use"
    mediaTitle: true
    media: ./assets/handoff-toolset03.webp
    alt: >
      Three examples from the Handoff Toolset Figma library: measurement bars
      spec'ing the padding on a filter tag, a callout giving a resize instruction,
      and a responsive spec table where every value is a token chip.
    mediaWidth: "640px"
    enlarge: true

  - type: image
    heading: "The component set behind them"
    mediaTitle: true
    media: ./assets/handoff-toolset02.webp
    alt: >
      The Handoff Toolset component library: measurement bars in two colors and both
      orientations with the label at either end, callouts in two colors across every
      pointer type, and the token chip.
    mediaWidth: "640px"
    href: "https://www.figma.com/community/file/1599213625577905854/handoff-toolset"
    linkBadge: "Open in Figma ↗"

  # The token chip is the piece worth dwelling on — it is the same idea as Dime's
  # token architecture, one layer up: Dime needed breakpoints spec'd as tokens, so
  # here I built the chip that draws that table. Consider making that link explicit
  # in 04a's body.

  # ══════════════ 05 — HALFTONE SVG ══════════════
  - type: section
    number: "05"
    heading: "Halftone SVG"
    problem: >
      Halftones give digital work a printed texture. The generators I tried either
      output raster, which falls apart when you scale it, or output vector and left
      the corners bare when I changed the angle. I wanted clean, scalable dots at any
      angle, so I wrote the algorithm.

  - type: subsection
    number: "05a"
    heading: "Full coverage at any angle"
    body: >
      If you rotate a dot grid that is only as big as the image, the corners come up
      empty. Palettary builds the grid across the image's full diagonal, rotates each
      point into place, then clips the result to the image with an SVG `clipPath`. The
      dots reach every edge at any angle.

  # The clipped side is a demonstration: Palettary's own dots, limited to an
  # image-sized grid. It is not a capture of another tool.
  - type: gallery
    heading: "Same image, same 45° angle"
    enlarge: true
    items:
      - media: ./assets/halftone-rotation-clipped.webp
        label: "Image-sized grid"
        body: "A demonstration of the problem. The rotated grid runs out before the corners."
        alt: "A halftone of a graffiti wall at 45 degrees with all four corners cut off diagonally and left blank."
      - media: ./assets/halftone-square.webp
        label: "Palettary"
        body: "The grid covers the full diagonal, so the dots reach every edge."
        alt: "The same halftone at 45 degrees with dots covering the whole image, corners included."

  - type: subsection
    number: "05b"
    heading: "Two grids, two algorithms"
    body: >
      The Square grid blurs the source, samples it smoothly, and scales each dot by
      *area*, so the ink follows the tone. It suits gradients and photos. The Diamond
      grid packs its rows closer, offsets every other one, and samples five points per
      dot. The result is chunkier, with higher contrast, and it suits line work and
      lettering.

  - type: gallery
    heading: "Same image, same settings"
    enlarge: true
    items:
      - media: ./assets/halftone-square.webp
        label: "Square"
        body: "Smooth tones, even dots."
        alt: "A graffiti wall as a square-grid halftone with soft, even tones."
      - media: ./assets/halftone-diamond.webp
        label: "Diamond"
        body: "Sharper edges, heavier contrast."
        alt: "The same wall as a diamond-grid halftone, where the graffiti outlines read clearly in heavy black."

  - type: subsection
    number: "05c"
    heading: "Gamma as a design control"
    body: >
      Dot weight decides whether a halftone reads or turns to mud. The gamma slider
      makes the whole image lighter or heavier without touching the source, so you can
      tune it for screen, riso, or press without a trip through Photoshop.

  - type: gallery
    heading: "Light, default, and heavy"
    enlarge: true
    items:
      - media: ./assets/halftone-gamma-light.webp
        label: "Gamma 2.6"
        body: "Light. Open highlights and smaller dots."
        alt: "The graffiti wall halftone at gamma 2.6, light and open."
      - media: ./assets/halftone-square.webp
        label: "Gamma 1.5"
        body: "The default."
        alt: "The graffiti wall halftone at gamma 1.5, the default weight."
      - media: ./assets/halftone-gamma-heavy.webp
        label: "Gamma 0.7"
        body: "Heavy. More ink across the whole image."
        alt: "The graffiti wall halftone at gamma 0.7, dark and dense."

  - type: subsection
    number: "05d"
    heading: "Knowing when to leave the browser"
    body: >
      Full CMYK separation needs four plates at four screen angles. That is a print
      production job, and it was too much to bolt onto a browser tool for designers
      who want one good halftone. So I made it its own product: **Rosette**, a
      command-line tool with its own identity, published on PyPI as
      `rosette-halftone`. The web tool stayed simple.

  - type: image
    heading: "Four plates, one composite"
    mediaTitle: true
    media: ./assets/rosette-cmyk-plates.webp
    alt: "A color halftone of a graffiti wall made with Rosette, above its four separate plates in cyan, magenta, yellow, and black."
    enlarge: true
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  # ══════════════ 06 — DEVICE MOCKUP ══════════════
  - type: section
    number: "06"
    heading: "Device Mockup"
    problem: >
      I often use device mockups to showcase a product, but I don't work in 3D modeling
      applications. I needed a simple way to put my own screens on a 3D device.

  - type: subsection
    number: "06a"
    heading: "3D models in the browser"
    body: >
      I built a lightweight, browser-based tool that swaps a product screen onto a 3D
      device. You load a `glb` file and choose a screenshot. Palettary finds the screen
      on the model, measures it, and fits the image to its shape. If it guesses wrong,
      you click the right part in the 3D preview. A top inset keeps the Dynamic Island
      off your header, and a matte option removes the gloss that can wash out your
      colors. Download a PNG, or a new GLB for Affinity or any 3D app. Your files never
      leave the browser.

  # No `side`, so the laptop runs large and centered: the 3D preview needs the pixels.
  - type: laptop
    heading: "A live 3D preview"
    media: ./assets/palettary-mockup-tool.mp4
    alt: "Screen recording of Device Mockup in a browser. A phone model loads, a screenshot of the Palettary home page replaces its screen, and the phone turns in the 3D preview."
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  # ══════════════ 07 — QR GENERATOR ══════════════
  - type: section
    number: "07"
    heading: "QR Generator"
    problem: >
      Most free QR generators route the code through their own domain. They can track
      the scans, and the code dies when the service does.

  - type: subsection
    number: "07a"
    heading: "Encoded directly"
    body: >
      Palettary encodes the destination directly into the code, so there is no
      redirect, expiry, or tracking. You can choose the dot shape, corner shape, and
      colors, add a logo and recolor it to match, and export a real vector file.

  - type: image
    heading: "Styles and logo embedding"
    mediaTitle: true
    media: ./assets/qr-variants.webp
    alt: "Four QR codes: square dots in black, rounded dots in green, round dots with a recolored Heartful Gardens logo, and rounded dots with the logo in full color."
    enlarge: true
    box:
      background: "#f0f3f7"
      padding: "2rem"
      radius: "16px"

  # ══════════════ IMPACT ══════════════
  - type: impact
    heading: "Impact"
    body: |
      Palettary runs at its own domain with five tools and nineteen curated palettes. I
      launched it on Product Hunt, published its library to Figma Community, and released
      its CMYK engine on PyPI as `rosette-halftone`. Palettary is open to
      palette submissions.
---

<!-- Prose here is optional; the template renders the `blocks` above.

     Shot list: every image is in place. The halftone, thumbnail, QR, and Rosette
     images are real output from the tools (source photo: rosette-halftone/images/broken.jpg).
     To replace one, drop a new file in assets/ with the same name.

     Order: sections run from most to least design-centric. Every tool gets its
     own number; "meeting designers where they work" is the thesis in 01a.

     Notes:
       • 04a's two images are capped at 640px.
       • -03 uses `enlarge` because the spec table's token names need to be readable.
       • -02 uses `href` instead — `href` wins over `enlarge` in ImageBlock, so it is
         one or the other. Swap if you would rather zoom it than link out.
       • Neither 04a image takes radius/border/shadow/box — the frame and shadow are
         already baked into the export.
       • handoff-toolset01.webp (the Community cover art) is unused. It is advertising
         rather than evidence, but it is there if you want a branded lead-in for 04.
-->
