---
title: MPD 杂记
date: 2026-12-26 17:39:46
updated:
tags:
  - mpd
categories:
  - 沉淀
  - 手记
keywords:
  - mpd
  - Music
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
MPD 全称 Music Player Daemon，用于后台播放音乐。ncmpcpp 是一款基于 MPD 的终端播放器。

```bash
sudo zypper install -y mpd ncmpcpp
```

新建配置文件 `~/.config/mpd/mpd.conf`：

```plaintext
music_directory "$XDG_MUSIC_DIR"
playlist_directory "$XDG_CONFIG_HOME/mpd/playlists"
db_file "$XDG_CONFIG_HOME/mpd/database"
log_file "$XDG_CONFIG_HOME/mpd/log"
audio_output {
  type "pipewire"
  name "pipewire"
}
audio_output {
  type "fifo"
  name "fifo"
  path "/tmp/mpd.fifo"
  format "44100:16:2"
}
```

其中，`pipiwire` 用于系统输出，`fifo` 用于音频可视化。

启动服务

```bash
systemctl --user enable --now mpd
```

在终端打开 `ncmpcpp`，输入 `2`，选择音乐文件夹；输入 `a`，将该文件夹下所有音乐添加到现在的播放列表。

输入 `1`，回到播放列表；输入 `S`，输入文件名 `myplaylist`，保存播放列表到文件。（下次可直接在 `2` 中选择该播放列表）

输入 `z`，开启随机播放；输入 `8`，查看可视化音频；输入 `+` 或 `-` 增减音量；输入 `<` 和 `>` 切换歌曲。

输入 `p`，停止播放；输入 `c`，清空播放列表；输入 `q`，退出程序。
