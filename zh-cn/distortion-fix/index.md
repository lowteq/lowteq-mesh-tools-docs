---
layout: default
lang: zh-CN
section: distortion-fix
title: ShapeKey Distortion Fix
---

<iframe class="guide-video"
  src="https://www.youtube-nocookie.com/embed/VBx3KxtD_Q8?playsinline=1"
  title="ShapeKey Distortion Fix 功能介绍"
  width="560" height="315"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="encrypted-media; picture-in-picture"
  allowfullscreen></iframe>

[BOOTH 商品页面](https://lowteq.booth.pm/items/9328455)

## 安装

ShapeKey Distortion Fix 随 **Lowteq Breasts ShapeKey Transfer** 一同提供。将下载的 ZIP 文件拖入 Blender 窗口即可安装。

## 可以做什么？

可以根据 Basis 等基准键，修复服装或饰品应用形态键后出现的扭曲。

## 使用方法

选中服装网格，将要修复的形态键设为当前形态键，然后进入**编辑模式**。在 **Lowteq** 选项卡中打开 **ShapeKey Distortion Fix**。

选中需要修复区域的顶点。

指定**基准键**（基準キー）。留空时使用 **Basis**。点击 **Fix** 执行修复。启用**影响选区外**时会打开预览。

在预览中，按住 **Alt** 并滚动鼠标滚轮可调整**过渡宽度**（つなぎ幅R）。切换**贴合周围形状**，可以查看修复部分与周围网格的衔接效果。调整完成后，按 **Enter** 确认，或按 **Esc** 取消。

### 选项

* 启用**贴合周围形状**（周囲に合わせる）后，所选部分会随选区外的形状调整，以便和周围网格衔接。
* 启用**影响选区外**（選択外への影響）后，修复也会作用于选区外过渡宽度范围内的顶点。
* 启用**仅限连通部分**（接続のみ）后，修复在选区外只影响与所选部分相连的网格，独立的部件保持原状。

![启用仅限连通部分和影响选区外，关闭贴合周围形状]({{ '/distortion-fix/images/connector-settings.png' | relative_url }})

修复单独部件的扭曲时，启用**仅限连通部分**，关闭**贴合周围形状**，然后执行修复。

<div class="guide-comparison">
  <figure>
    <figcaption>修复前</figcaption>
    <a href="{{ '/distortion-fix/images/connector-before.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/connector-before.jpg' | relative_url }}" alt="连接扣修复前" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>修复后</figcaption>
    <a href="{{ '/distortion-fix/images/connector-after.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/connector-after.jpg' | relative_url }}" alt="连接扣修复后" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
</div>

![启用贴合周围形状、影响选区外和仅限连通部分]({{ '/distortion-fix/images/strap-settings.png' | relative_url }})

需要修复局部变形时，选中该区段的顶点，并启用**贴合周围形状**。

<div class="guide-comparison">
  <figure>
    <figcaption>修复前</figcaption>
    <a href="{{ '/distortion-fix/images/strap-before.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/strap-before.jpg' | relative_url }}" alt="肩带修复前" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>修复后</figcaption>
    <a href="{{ '/distortion-fix/images/strap-after.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/strap-after.jpg' | relative_url }}" alt="肩带修复后" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
</div>
