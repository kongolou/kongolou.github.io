---
title: Docker 杂记（四）Kavita 篇
date: 2026-08-09 12:46:19
updated: 2026-12-26 16:32:02
tags:
  - Docker
  - Kavita
categories:
  - 沉淀
  - 手记
keywords:
  - Docker
  - Kavita
  - 容器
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
Kavita 是一个开源的图书管理系统，提供了一个简单易用的界面，可用于漫画作品的收藏与整理。

这里采取了 linuxserver 提供的镜像，相比官方镜像，该镜像新增了宿主权限环境变量 `PUID` 和 `PGID` 的设置，并且将配置目录由 `/kavita/config` 迁移到了 `config`[^1]：

```yaml
services:
  kavita:
    image: linuxserver/kavita:latest
    container_name: kavita
    volumes:
      - /volume1/media:/data:ro
      - ./config:/config
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
    ports:
      - "5000:5000"
    restart: unless-stopped
```

理想的漫画目录结构为：`Library Root/Series Name/Series Name-v01.cbz`[^2]。

建议在所有的漫画归档文件（如 CBZ）中嵌入 ComicInfo.xml 元数据文件[^3]以方便管理。

[^1]: [kavita - LinuxServer.io](https://docs.linuxserver.io/images/docker-kavita/)
[^2]: [Kavita Wiki - Library Scanner](https://wiki.kavitareader.com/guides/scanner/)
[^3]: [Kavita Wiki - Comics and Manga Metadata](https://wiki.kavitareader.com/guides/metadata/comics/)
