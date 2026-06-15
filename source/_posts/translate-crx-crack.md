---
title: 破解：划词翻译 chrome 扩展程序
date: 2022-08-25 15:56:05
tags:
---
替换内容（正则表达式）

| 查找                                              | 替换  |
| ------------------------------------------------- | ----- |
| `null==.\?void 0:.\.vipActivated`               | `1` |
| `null==..\?void 0:..\.vipActivated`             | `1` |
| `void 0===.\?void 0:.\.vipActivated`            | `1` |
| `void 0===..\?void 0:..\.vipActivated` （可能） | `1` |
| `.\.vipActivated`                               | `1` |
| `null==.\?void 0:.\.forever`                    | `1` |
| `null==..\?void 0:..\.forever` （可能）         | `1` |
| `void 0===.\?void 0:.\.forever`                 | `1` |
| `void 0===..\?void 0:..\.forever` （可能）      | `1` |
| `.\.forever`                                    | `1` |

重新打包时，原 crx 中包含的 `_metadata` 文件夹是不需要的

2023.01.08更新（版本9.2.2）

| 原始值(示例)                         | 正则化查询                             | 替换值 |
| ------------------------------------ | -------------------------------------- | ------ |
| `null!=M&&M.vipActivated`          | `null!=.&&.\.vipActivated`           | `1`  |
| `null==M?void 0:M.vipActivated`    | `null==.\?void 0:.\.vipActivated`    | `1`  |
| `void 0!==e&&e.vipActivated`       | `void 0!==.&&.\.vipActivated`        | `1`  |
| `void 0===t?void 0:t.vipActivated` | `void 0===.\?void 0:.\.vipActivated` | `1`  |
| `e.vipActivated`                   | `.\.vipActivated`                    | `1`  |
| `null!=t&&t.forever`               | `null!=.&&.\.forever`                | `1`  |
| `null==n?void 0:n.forever`         | `null==.\?void 0:.\.forever`         | `1`  |
| `t.forever`                        | `.\.forever`                         | `1`  |

或者仅替换如下内容，并且登录用户
.\.vipActivated
.\.forever
