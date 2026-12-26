---
title: Docker 杂记（五）Navidrome 篇
date: 2026-12-26 16:34:21
updated:
tags:
  - Docker
  - Navidrome
  - Podman
categories:
  - 沉淀
  - 手记
keywords:
  - Docker
  - Navidrome
  - Music
  - Podman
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
Navidrome 是一款网页音乐播放器。

这次我们直接在 OpenSUSE 上使用 Podman 部署，播放本地音乐。

## 环境

像 OpenSUSE、Fedora 这类发行版上通常预装了 Podman。如果 `which podman` 未找到指令，可以通过以下指令安装：

```bash
sudo zypper mr -e repo-oss
sudo zypper install -y podman
```

随后开启用户级服务：

```bash
systemctl --user enable --now podman.socket
```

### 镜像

新建或修改用户级配置即可：

```bash
nvim ~/.config/containers/registries.conf
```

```plaintext
unqualified-search-registries = ["docker.io"]

[[registry]]
prefix = "docker.io"
location = "docker.io"

[[registry.mirror]]
location = "docker.1ms.run"
```

### 脚本

此外，我们还需要安装一个脚本以便我们使用 `podman compose` 命令：

```bash
sudo zypper install -y podman-compose
```

这通常会下载 `python313-podman-compose` 之类的包。

## 部署

创建目录并编辑文件：

```bash
mkdir ~/docker/navidrome/data
nvim ~/docker/navidrome/docker-compose.yml
```

写入以下内容

```yaml
services:
  navidrome:
    image: navidrome/navidrome:latest
    user: 1000:1000
    ports:
      - "4533:4533"
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
      - ND_LOGLEVEL=info
      - ND_SCANSCHEDULE=1h
      - ND_SESSIONTIMEOUT=24h
      - ND_DEFAULTLANGUAGE=zh-Hans
      - ND_ENABLETRANSCODINGCACHE=true
    volumes:
      # OpenSUSE 采用 SELinux 所以挂载方式要加 z
      # 建议使用绝对路径，这里使用了相对路径
      - "./data:/data:z"
      - "~/Music:/music:ro,z"
    userns_mode: keep-id # 添加这一行，让容器内的 UID 与宿主机当前用户保持一致，跳过命名空间重映射。
```

直接运行：

```bash
podman compose -f ~/docker/navidrome/docker-compose.yml up -d
```

或

```bash
cd ~/docker/navidrome
podman compose up -d
```

加 `-d` 不会占用现在的终端，服务运行在 `http://127.0.0.1:4533`。

关闭容器运行 `podman compose stop`，下次可通过 `podman compose start` 恢复。

移除容器运行 `podman compose down`。

### GUI

可以通过 `flatpak` 指令安装 Pods 更便捷地查看和管理容器。

```bash
flatpak install com.github.marhkb.Pods
```
