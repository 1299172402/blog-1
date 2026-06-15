---
title: 破解：划词翻译 chrome 扩展程序
date: 2022-08-25 15:56:05
tags:
---



替换内容（正则表达式）

| 查找                                            | 替换 |
| ----------------------------------------------- | ---- |
| `null==.\?void 0:.\.vipActivated`               | `1`  |
| `null==..\?void 0:..\.vipActivated`             | `1`  |
| `void 0===.\?void 0:.\.vipActivated`            | `1`  |
| `void 0===..\?void 0:..\.vipActivated` （可能） | `1`  |
| `.\.vipActivated`                               | `1`  |
| `null==.\?void 0:.\.forever`                    | `1`  |
| `null==..\?void 0:..\.forever` （可能）         | `1`  |
| `void 0===.\?void 0:.\.forever`                 | `1`  |
| `void 0===..\?void 0:..\.forever` （可能）      | `1`  |
| `.\.forever`                                    | `1`  |

重新打包时，原 crx 中包含的 `_metadata` 文件夹是不需要的
