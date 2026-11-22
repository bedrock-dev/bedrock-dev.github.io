---
layout: bm-article
title: 其他功能
description: BedrockMap 中不属于主要编辑流程的独立工具。
prev:
  text: NBT 编辑器
  link: /bm/guide/nbt.html
next:
  text: FAQ
  link: /bm/guide/faq.html
---

# 其他功能

这里收录不属于主要编辑流程的独立工具。目前只有 mcstructure 文件预览。

## 1. mcstructure 文件预览

### 1.1 职责

独立打开的 `.mcstructure` 使用只读预览，不会导入世界，也不会修改原文件。它适合在导入世界前确认结构内容和外形。

### 1.2 进入方式

在欢迎页选择 **打开文件** 并选中 `.mcstructure`，或者把文件直接拖进窗口。BedrockMap 会为它创建独立的 mcstructure 会话。

### 1.3 功能

预览页提供可旋转、缩放和平移的 3D 体素场景。宽屏还会显示只读 NBT 树，用于检查结构坐标、尺寸、方块数据和实体；窄屏只显示 3D 预览。

预览中的方块同样使用颜色表示，不包含方块纹理和方块模型。需要把结构放入世界时，应使用 [3D 视图](/bm/guide/voxel3d.html)的导入功能。
