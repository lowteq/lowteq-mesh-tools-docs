---
layout: default
lang: en
section: distortion-fix
title: ShapeKey Distortion Fix
---

<iframe class="guide-video"
  src="https://www.youtube-nocookie.com/embed/VBx3KxtD_Q8?playsinline=1"
  title="ShapeKey Distortion Fix overview"
  width="560" height="315"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="encrypted-media; picture-in-picture"
  allowfullscreen></iframe>

[Product page on BOOTH](https://lowteq.booth.pm/items/9328455)

## Installation

ShapeKey Distortion Fix comes with **Lowteq Breasts ShapeKey Transfer**. Drag and drop the downloaded ZIP file into Blender to install it.

## What does it do?

Use a reference key such as **Basis** to correct distortions introduced by shape keys in clothing and accessories.

## How to use

Select the clothing mesh and activate the shape key you want to fix. Enter **Edit Mode** and open **ShapeKey Distortion Fix** in the **Lowteq** tab.

Select the vertices you want to correct.

Choose the **Reference Key** (基準キー). Leave the field blank to use **Basis**. Click **Fix** to run the correction. If **Affect Outside Selection** is enabled, a preview opens.

In the preview, hold **Alt** and scroll to adjust the **Transition Width** (つなぎ幅R). Toggle **Fit to Surroundings** to see how the corrected area blends into the surrounding shape. Press **Enter** to confirm or **Esc** to cancel.

### Options

* **Fit to Surroundings** (周囲に合わせる) reshapes the selected area to match the surrounding mesh outside the selection.
* **Affect Outside Selection** (選択外への影響) extends the correction beyond the selection, within the transition width.
* **Connected Only** (接続のみ) limits the correction outside the selection to mesh connected to the selected vertices. Separate parts are unaffected.

![Connected Only and Affect Outside Selection enabled, with Fit to Surroundings disabled]({{ '/distortion-fix/images/connector-settings.png' | relative_url }})

When fixing distortion in an individual part, enable **Connected Only** and turn off **Fit to Surroundings**.

<div class="guide-comparison">
  <figure>
    <figcaption>Before Fix</figcaption>
    <a href="{{ '/distortion-fix/images/connector-before.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/connector-before.jpg' | relative_url }}" alt="Connector ring before correction" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>After Fix</figcaption>
    <a href="{{ '/distortion-fix/images/connector-after.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/connector-after.jpg' | relative_url }}" alt="Connector ring after correction" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
</div>

![Fit to Surroundings, Affect Outside Selection, and Connected Only enabled]({{ '/distortion-fix/images/strap-settings.png' | relative_url }})

When selecting vertices in just the distorted section of a part, enable **Fit to Surroundings**.

<div class="guide-comparison">
  <figure>
    <figcaption>Before Fix</figcaption>
    <a href="{{ '/distortion-fix/images/strap-before.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/strap-before.jpg' | relative_url }}" alt="Shoulder strap before correction" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>After Fix</figcaption>
    <a href="{{ '/distortion-fix/images/strap-after.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/strap-after.jpg' | relative_url }}" alt="Shoulder strap after correction" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
</div>
