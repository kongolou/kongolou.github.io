---
title: 在 Linux 上开始 Bilibili 直播
date: 2026-12-05 14:31:02
updated: 2026-12-26 11:11:10
tags:
  - Linux
  - OBS Studio
  - Bilibili
  - 哔哩哔哩
  - Live
  - 直播
categories:
  - 沉淀
  - 手记
keywords:
  - Linux
  - OBS Studio
  - Bilibili
  - 哔哩哔哩
  - Live
  - 直播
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
本文为 Bilibili 直播教程[^1] OBS 开播一节的补充。

## 推流码

因为平台作了 5000 粉丝的限制[^2]，所以小主播不能获取推流码。然而有许多工具可以解决这一点。

在 OBS Studio 直播设置中选择“Bilibili Live RTMP | 哔哩哔哩直播 - RTMP”，每次开播前需要输入一次推流码。
推流码形如：`?streamname=live...`。

## 弹幕姬

Linux 发行版不推荐预制二进制程序，最好的办法就是从源码构建。

以雾幕为例，按照开发文档启动弹幕姬服务后，在 OBS Studio 中引入浏览器源：`http://127.0.0.1:8373/obs?size=22`，设置宽 450px，高 800px。

## 其他

### 心率

通过手机蓝牙连接受支持的心率采集器，Pulsoid 可以实现心率的实时显示。[^3]

选择样式并在 OBS Studio 场景中引入浏览器源，设置宽 160px，高 80px。

### 音乐盒

LX Music 可以导入本地歌曲播放，同时能够开放 API 调用[^4]。

可以编写一个简单的音乐盒网页 `lx-mini-player.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LX Mini Player</title>
<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  html, body {
    width: 100%;
    height: 100%;
    background: transparent;
    overflow: hidden;
  }

  .player {
    display: flex;
    align-items: flex-start;
    justify-content: flex-start;
    gap: 10px;
    padding: 6px;
    width: fit-content;
    max-width: 100%;
  }

  .cover {
    flex-shrink: 0;
    width: 56px;
    height: 56px;
    display: block;
    object-fit: cover;
  }

  .info {
    display: flex;
    flex-direction: column;
    justify-content: center;
    min-width: 0;
    flex: 1;
    height: 56px;
  }

  .song-name,
  .artist {
    font-family: "Maple Mono", "Maple Mono NF", monospace;
    font-size: 17px;
    line-height: 1.5;
    color: #fff;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    text-align: left;
  }

  .song-name {
    font-weight: 600;
  }

  .artist {
    font-weight: 400;
    color: rgba(255, 255, 255, 0.85);
  }
</style>
</head>
<body>

<div class="player">
  <img class="cover" id="cover" src="" alt="" style="display:none;">
  <div class="info">
    <div class="song-name" id="songName">等待 LX Music 播放…</div>
    <div class="artist" id="artist">—</div>
  </div>
</div>

<script>
(function () {
  const API_BASE = 'http://127.0.0.1:23330';
  const POLL_INTERVAL = 500;

  const coverEl = document.getElementById('cover');
  const songNameEl = document.getElementById('songName');
  const artistEl = document.getElementById('artist');

  let lastPicUrl = '';
  let lastName = '';
  let lastSinger = '';

  async function fetchStatus() {
    try {
      const res = await fetch(
        API_BASE + '/status?filter=name,singer,picUrl',
        { cache: 'no-store' }
      );
      if (!res.ok) throw new Error('HTTP ' + res.status);
      return await res.json();
    } catch (e) {
      return null;
    }
  }

  function updateUI(data) {
    if (!data) return;

    const picUrl = data.picUrl || '';
    if (picUrl && picUrl !== lastPicUrl) {
      lastPicUrl = picUrl;
      coverEl.src = picUrl;
      coverEl.style.display = 'block';
      coverEl.onerror = function () {
        coverEl.style.display = 'none';
        lastPicUrl = '';
      };
    } else if (!picUrl && lastPicUrl) {
      lastPicUrl = '';
      coverEl.style.display = 'none';
    }

    const name = data.name || '';
    if (name !== lastName) {
      lastName = name;
      songNameEl.textContent = name || '等待 LX Music 播放…';
    }

    const singer = data.singer || '';
    if (singer !== lastSinger) {
      lastSinger = singer;
      artistEl.textContent = singer || '—';
    }
  }

  async function tick() {
    const data = await fetchStatus();
    updateUI(data);
  }

  tick();
  setInterval(tick, POLL_INTERVAL);
})();
</script>

</body>
</html>
```

{% note info %}
这里网页使用了 Maple Mono 字体，可自行替换。
{% endnote %}

进入 `lx-mini-player.html` 所在目录，通过 Python 内置模块在本地 23331 端口开启监听：

```bash
python3 -m http.server 23331 --bind 127.0.0.1
```

在 OBS Studio 场景中引入浏览器源：`http://127.0.0.1:23331/lx-mini-player.html`，设置宽 320px，高 80px。

{% note info %}
这种方法可以规避浏览器源直接选择本地 HTML 文件引发的异常:
[Browser Source appears to have incorrect prefix for Local Files](https://obsproject.com/forum/threads/browser-source-appears-to-have-incorrect-prefix-for-local-files.187002/#top#1)
{% endnote %}

[^1]: [如何成为主播](https://link.bilibili.com/p/help/index?id=4#/tools-tutorial)
[^2]: [哔哩哔哩第三方开播权限问题排查指南](https://www.bilibili.com/blackboard/activity-pSrb2KQb6G.html)
[^3]: [Setup Pulsoid](https://pulsoid.net/ui/welcome?section=get-started)
[^4]: [开放 API 服务](https://lyswhut.github.io/lx-music-doc/desktop/open-api)
