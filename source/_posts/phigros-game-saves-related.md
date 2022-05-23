---
title: Phigros 存档转移教程
date: 2022-02-19 19:08:38
tags:
---

要求

- 两个手机上安装的 Phigros 版本需要相同

- 在执行 adb 命令时需要保证 Phigros 在前台运行

  

## 连接手机

```
adb devices
```

## 运行 Phigros ，然后开始备份

```shell
adb backup -f phi.db -noapk -noshared -nosystem com.PigeonGames.Phigros
```

在手机端确认（无需输入密码），备份完成后当前文件夹应该会多一个名为phi.ab的文件（大小约7-9MB）

**注意：** 若产生0-1KB的无效文件，则一定要**在备份时运行Phigros**。

## 还原备份的数据

在新手机上连接 adb ，运行 Phigros ，执行以下内容

```shell
adb restore phi.db
```

