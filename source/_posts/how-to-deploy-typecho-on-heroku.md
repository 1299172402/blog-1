---
title: 如何在 heroku 上部署 typecho
date: 2021-10-23 17:35:50
tags:
---

## 安装 Git 和 Heroku CLI

访问 [Git - Downloads (git-scm.com)](https://git-scm.com/downloads)

选择操作系统

{% asset_img image-20210731202204923.png %}


转到新标签页后会根据你的系统下载对应的版本

{% asset_img image-20210731203019805.png %}


git的安装选项参照 [Windows系统Git安装教程（详解Git安装过程） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/242540359) 文章就基本可以了

另外附带一提：这里我勾选了 Add a Git Bash Profile to Windows Terminal （Git安装包的版本是 2.32.0），猜测是可以在cmd中直接运行意思。

{% asset_img image-20210731203546459.png %}


之后是安装 heroku-cli

[The Heroku CLI | Heroku Dev Center](https://devcenter.heroku.com/articles/heroku-cli) 

{% asset_img image-20210731203920203.png %}

在此处根据你的系统选择安装即可。

如果在安装过程中有类似 Add to PATH 记得打勾就可以了。

安装完成后试一下是否可用

```
heroku version
```

顺便再登陆一下（此步骤可能需要全球上网）

```
heroku login
```

#### （可选） 如何注册并使用 heroku

请注意，注册及登录过程中可能需要 Google验证码 reCAPTCHA （此步骤可能需要全球上网），以及 heroku 可能本身的不稳定性（此步骤可能需要全球上网）。

进入 https://heroku.com/ 右上角单击 Sign Up，键入个人信息，qq邮箱似乎不可以使用，请使用其他邮箱。最后点击下方的 CREATE FREE ACCOUNT 即可。

## 准备安装 typecho

先从 [rvvcim/typecho-on-heroku: 在 Heroku 上部署基于 PHP + Apache + PostgreSQL/MySQL 环境的 Typecho。 (github.com)](https://github.com/rvvcim/typecho-on-heroku) $^{[1]}$按 Download ZIP 下载源码，并解压缩

{% asset_img image-20210801181832266.png %}


再从 [typecho/typecho: A PHP Blogging Platform. Simple and Powerful. (github.com) ](https://github.com/typecho/typecho) 下载源码，并解压缩到上一个文件夹里的 Typecho 文件夹内

{% asset_img image-20210731204427045.png %}


回到 typecho-on-heroku 文件夹，**注意不是里面的Typecho文件夹**，在git里执行以下命令

### 初始化git仓库

```bash
git init
git add .
git commit -m 'init blog'
```

### 新建heroku应用

免费用户（或者是未绑定信用卡用户？）最多只能创建5个应用

```
heroku create
```

### 重命名你的应用

xxxxx 处是应用的新名字，需要别人未使用的名称

```
heroku rename xxxxx
```

### 配置数据库

Heroku 提供了 MySQL 和 PgSQL 两种数据库，以插件形式添加，并各有一定免费额度，两种数据库**二选一**即可。**其中 PgSQL 不需要绑定信用卡，My SQL 则需要。**

添加 MySQL 插件

```
heroku addons:create jawsdb-maria:kitefin
```

添加 PgSQL 插件

```
heroku addons:create heroku-postgresql:hobby-dev
```

添加完 MySQL/PgSQL后，前往 [Heroku 管理面板](https://dashboard.heroku.com/apps)，找到刚才新建的应用，点击导航栏中的 Settings ，找到 Config Vars 项，点击 Reveal Config Vars，将信息按以下格式分割，填入 typecho-on-heroku/Typecho/config.inc.php 文件内。

{% asset_img image-20210801184640194.png %}


| NAME  | KEY              | VALUE                                             |
| :---- | :--------------- | :------------------------------------------------ |
| MySQL | JAWSDB_MARIA_URL | mysql://用户名:密码@数据库地址:3306/数据库名称    |
| PgSQL | DATABASE_URL     | postgres://用户名:密码@数据库地址:5432/数据库名称 |

```php
/** 定义MySQL数据库参数 */
/**与下方PgSQL参数无法共存，请选择一项进行填写
$db = new Typecho_Db('Pdo_Mysql', 'typecho_');
$db->addServer(array (
  'host' => '数据库地址',
  'user' => '数据库用户名',
  'password' => '数据库密码',
  'charset' => 'utf8mb4',
  'port' => '3306',
  'database' => '数据库名称',
  'engine' => 'MyISAM',
), Typecho_Db::READ | Typecho_Db::WRITE);
Typecho_Db::set($db);        **/


/** 定义PgSQL数据库参数 */
/**与上方MySQL参数无法共存，请选择一项进行填写
$db = new Typecho_Db('Pdo_Pgsql', 'typecho_');
$db->addServer(array (
  'host' => '数据库地址',
  'user' => '数据库用户名',
  'password' => '数据库密码',
  'charset' => 'utf8',
  'port' => '5432',
  'database' => '数据库名称',
), Typecho_Db::READ | Typecho_Db::WRITE);
Typecho_Db::set($db);        **/
```

取消其中一项的注释并填写配置后，更新仓库并 push

```bash
git add .
git commit -m 'update config'
git push heroku master
```

## 初始化配置 typecho

打开 `https://你应用的新名字.herokuapp.com/install.php` 进行下一步安装

进入安装欢迎界面后，点击 我准备好了，开始下一步。

初始化配置时根据之前使用的数据库类型，选择 Pdo驱动mysql适配器 或 Pdo驱动pgsql适配器。 heroku 支持 Pdo ，可以使用。下方数据库的信息就按照之前填入 config.inc.php 的信息填写。

其他配置按说明填写即可。

## 开始你的博客站点

安装完成后

进入 `https://你应用的新名字.herokuapp.com` 站点即可看见你的博客

进入 `https://你应用的新名字.herokuapp.com/admin/login.php` 登录后即可管理你的博客

## 美化与添加插件

你可以在 [Typecho主题模板站](https://typecho.me/) 查找你喜欢的主题，在其子网站 [Typecho插件](https://plugins.typecho.me/) 添加你所喜欢的插件

具体方法如下

下载主题模板或插件，解压后对应放入 typecho-on-heroku\Typecho\usr 目录下的 themes 文件夹（主题） 或 plugins 文件夹（插件），可以一次更新多个主题或插件。

然后更新并push仓库。

```bash
git add .
git commit -m 'update usr'
git push heroku master
```

之后可以在后台选择更换外观和进行插件管理。

#### （可选）使用代理push

当网速较慢，而需要push的文件过多过大时，可以为 git 设置代理。

注意，即使是全局代理，git 也会使用自己的网络传输。

以某软件为例，启动代理后窗口的左下角显示即为本机代理及端口。

{% asset_img image-20210801191514195.png %}


则按照此地址为 http(s) 设置 socks5 代理

```
git config --global http.proxy socks5://127.0.0.1:10808
git config --global https.proxy socks5://127.0.0.1:10808
```

或者按照此地址为 http(s) 设置 http(s) 代理

```
git config --global http.proxy http://127.0.0.1:10809
git config --global https.proxy https://127.0.0.1:10809
```

显示修改后的代理

```
git config --global --get http.proxy
git config --global --get https.proxys
```

取消代理

```
git config --global --unset http.proxy
git config --global --unset https.proxy
```

设置后速度会有一定的提升，但也可能需要长时间等待，请保持耐心。

## 参考资料

- [1] [Heroku部署安装Typecho - 无名小筑 (rvvc.im)](https://blog.rvvc.im/posts/typechoonheroku.html)

