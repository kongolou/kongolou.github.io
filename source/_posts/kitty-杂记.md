---
title: kitty 杂记
date: 2026-12-26 18:13:04
updated:
tags:
  - kitty
categories:
  - 沉淀
  - 手记
keywords:
  - kitty
  - Terminal
description:
top_img:
comments:
cover:
toc:
toc_number:
toc_style_simple:
copyright:
copyright_author:
copyright_author_href:
copyright_url:
copyright_info:
mathjax:
katex:
aplayer:
highlight_shrink:
aside:
abcjs:
---
> kitty is a fast, feature-rich, cross-platform, GPU based terminal.

在 OpenSUSE 上安装 kitty 只需：

```bash
sudo zypper install -y kitty
```

以下是个人用的配置，配置文件路径在 `~/.config/kitty/kitty.conf`。

```plaintext
include current-theme.conf
font_family      Maple Mono NF CN
bold_font        auto
italic_font      auto
bold_italic_font auto
font_size 14.0
copy_on_select yes
mouse_map middle release ungrabbed paste_from_selection
mouse_map left press ungrabbed mouse_selection normal
mouse_map left doublepress ungrabbed mouse_selection word
mouse_map left triplepress ungrabbed mouse_selection line
allow_hyperlinks yes
map shift+enter send_text all \x1b\r
```

包含了主题字体设置、光标选择复制、鼠标中键粘贴、左键移动光标、左键双击选词、左键三击选段、点击链接跳转等。
