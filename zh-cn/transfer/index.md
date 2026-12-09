---
layout: default
lang: zh-CN
section: transfer
title: "Lowteq Breasts ShapeKey Transfer 使用指南"
---

[BOOTH 商品页面](https://lowteq.booth.pm/items/9328455)

## 安装

将下载的 ZIP 文件拖入 Blender 窗口进行安装。

## 可以做什么？

可以将角色的胸部形态键自然地传递到服装上。

## 使用方法

在 Lowteq 选项卡中可以找到 Lowteq Breasts ShapeKey Transfer。

在物体模式下，**选中要接收形态键的服装网格**，然后打开 Lowteq Breasts ShapeKey Transfer。
将角色的素体设置为**源素体**。

点击**刷新键列表**，勾选要传递的形态键（仅限用于调整胸部大小的形态键）。

![用于选择源素体和要传递的形态键的面板]({{ '/transfer/images/transfer-settings.png' | relative_url }})

有些形态键需要将另一个形态键设为 1.0 后使用，例如爱莉的 `Breasts_Flat`。要传递这个形态键，点击**添加形态键前置关系**，将**输出键**设为 `Breasts_Flat`，将**前置键**设为 `Breasts_Small`。

如果有需要保留原有外形的部件（通常是刚性部件），可以使用**形状保持组**。

点击**编辑形状保持组**进入编辑模式。

![用于设置形状保持组 Color ID 的面板]({{ '/transfer/images/shape-preservation-groups.png' | relative_url }})

选中要整体保持外形的部件，在相应的 Color ID 上点击**设置**。

返回物体模式，点击**传递形态键**。

![Blender 的传递形态键按钮]({{ '/transfer/images/transfer-button.png' | relative_url }})

处理大约需要 1 分钟。

确认所选的形态键已传递到服装网格上。🎉
