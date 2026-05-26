---
title: liveserver插件无法打开浏览器问题修复
tags: 经验分享
cover: 'https://ae01.alicdn.com/kf/H3882450d979642b08ab72b65c3109d50d.png'
abbrlink: bb506e3a
date: 2022-02-11 22:23:54
---
<center><h1>liveserver插件无法打开浏览器问题修复</h1></center>

## 问题描述

vscode在使用liveserver插件测试网页时无法自动弹出浏览器

## 解决方法
打开电脑设置，找到“关于”，打开高级系统设置
![图片](https://ae01.alicdn.com/kf/H561119bb81dc4210a74c9a46c2384114N.png)

打开环境变量

![图片](https://ae01.alicdn.com/kf/H19803ae34adb4176a9c20d6beb397284l.png)

找到Path点击编辑

![图片](https://ae01.alicdn.com/kf/H05601bbdb6134fe1bd2e43436162b746b.png)

新增以下内容并保存

![图片](https://ae01.alicdn.com/kf/He3c7a562ad8b4d4e92fe03eb6e5f9ac9w.png)

``` Text

    C:\Program Files\Common Files\IntelWirelessCommon

    %SystemRoot%\system32

    %SystemRoot%

    %SystemRoot%\System32\Wbem

    %SYSTEMROOT%\System32\WindowsPowerShell\v1.0\

    %SYSTEMROOT%\System32\OpenSSH\

    C:\Program Files (x86)]Intel\Intel® Processor Graphics
```