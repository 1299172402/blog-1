---
title: 常用安装环境
date: 2022-08-25 15:05:23
tags:
---

## Node.js

[下载 | Node.js (nodejs.org)](https://nodejs.org/zh-cn/download/)

## npm (新淘宝源) 

```bash
npm config set registry https://registry.npmmirror.com/
```



## Ubuntu

#### USTC 中国科学技术大学 

- https://mirrors.ustc.edu.cn/ubuntu-releases/focal/ubuntu-20.04.4-desktop-amd64.iso
- [Ubuntu 源使用帮助 — USTC Mirror Help 文档](https://mirrors.ustc.edu.cn/help/ubuntu.html) 

- 图形界面软件源配置说明

#### Tsinghua 清华大学 

- https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/20.04.4/ubuntu-20.04.4-desktop-amd64.iso
- [ubuntu | 镜像站使用帮助 | 清华大学开源软件镜像站 | Tsinghua Open Source Mirror](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/) 
- 命令行软件源配置说明

#### Ubuntu Server 安装时 Configure Ubuntu archive mirror

```
https://mirrors.tuna.tsinghua.edu.cn/ubuntu/
```



## PyPI (清华源)

```
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```



## Go (Goproxy.cn)

```
go env -w GO111MODULE=on
go env -w GOPROXY=https://goproxy.cn,direct
```

