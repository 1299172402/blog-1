---
title: 提取小程序代码的方式
date: 2022-05-18 13:34:54
tags:
---



1.  登录电脑版微信，访问小程序
2.  到以下目录找到

C:\Users\用户名\Documents\WeChat Files\Applet\wxd2bebfc67ee4a7eb\82

{% asset_img image-20210901222317798.png Image %}
<!-- ![](./get-wx-applet-code/image-20210901222317798.png) -->

其中wxd2bebfc67ee4a7eb是小程序的wxid

3. 使用 [BlackTrace/pc_wxapkg_decrypt: windows pc端wxpkg文件解密（非解包）](https://github.com/BlackTrace/pc_wxapkg_decrypt)仅仅对 `__APP__.wxapkg` 进行解包

4. 将解包后的`__APP__.wxapkg`和另外两个没有解包的拖入linux虚拟机中

5. 在虚拟机中使用 [xuedingmiaojun/wxappUnpacker: 小程序反编译(支持分包) (github.com)](https://github.com/xuedingmiaojun/wxappUnpacker) 下载ZIP后解压缩

6. 直接开始安装（可以先添加淘宝npm）（不要再去按照他的安装依赖）

   ```js
   npm install
   ```

7. 安装完成后仅反编译主包即可

   ```
   ./bingo.sh '/home/用户名/Desktop/aaaaaaaaaaaaaaaaa/2/__APP__.wxapkg'
   ```

8. 反编译完成后，如图`__APP__`就是源代码包

   {% asset_img image-20210901223654334.png Image %}

9. 将此包放入微信开发工具里即可使用

   {% asset_img image-20210901223856268.png Image %}

## 后注

不建议使用安卓模拟器的包，一次也没成功，打开运行时说无法找到.wxml文件
