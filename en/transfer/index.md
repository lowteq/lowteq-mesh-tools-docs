---
layout: default
lang: en
section: transfer
title: "Lowteq Breasts ShapeKey Transfer Guide"
---

[Product page on BOOTH](https://lowteq.booth.pm/items/9328455)

## Installation

Drag and drop the downloaded ZIP file into Blender to install the add-on.

## What does it do?

This add-on cleanly transfers your avatar's breast shape keys to clothing.

## How to use

You can find Lowteq Breasts ShapeKey Transfer in the Lowteq tab.

In Object Mode, **select the outfit mesh that should receive the shape keys**, then open Lowteq Breasts ShapeKey Transfer.
Set **Source Body** to your avatar's body mesh.

Click **Refresh Key List**, then check the shape keys you want to transfer. Select only keys that change breast size.

![Panel for choosing the source body and the shape keys to transfer]({{ '/transfer/images/transfer-settings.png' | relative_url }})

Some keys require another shape key to be set to 1.0. For example, to transfer Airi's `Breasts_Flat`, click **Add Shape Key Prerequisite**, set **Output Key** to `Breasts_Flat`, and set **Prerequisite Key** to `Breasts_Small`.

Use **Shape Hold Groups** for parts that should keep their shape, such as rigid pieces.

Click **Edit Shape Hold Groups** to enter Edit Mode.

![Panel for setting Color IDs for shape hold groups]({{ '/transfer/images/shape-preservation-groups.png' | relative_url }})

Select the vertices of a piece that should keep its shape as a unit, then click **Set** for its Color ID.

Return to Object Mode and click **Transfer Shape Keys**.

![Transfer Shape Keys button in Blender]({{ '/transfer/images/transfer-button.png' | relative_url }})

Processing takes about one minute.

Check that the selected shape keys have been transferred to the outfit. 🎉
