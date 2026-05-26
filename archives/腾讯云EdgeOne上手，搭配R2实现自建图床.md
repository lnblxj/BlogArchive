---
title: "腾讯云EdgeOne上手，搭配R2实现自建图床"
categories: 经验分享
tags: ['EdgeOne','R2','CDN','图床']
id: "eeec40bc32922dfb"
date: 2025-08-02 19:04:23
cover: "https://img.sboxm.top/2025/08/de0f8769b6118406c46808b03d7b6ce7.webp"
---
:::note
  2025年6月，腾讯云EdgeOne CDN正式内测，免费套餐提供不计量 DDoS 防护、不计量 CDN 流量、包含中国节点。
::: 

### 先上测速结果

测试站点部署在全球可用区（不含中国大陆），测试时间为网络晚高峰时段

EO似乎阻止了某些测速点对节点的访问

测试图片为本站头像 https://img.sboxm.top/6829e6aa58cb8da5c8fb30ce.jpg

#### R2直接访问

![](https://img.sboxm.top/2025/08/60eb4cb34624a6a9975ce4531bdfc730.webp)

#### EO加速后访问

![](https://img.sboxm.top/2025/08/3a07dbd3f0d52815fde861b08cf63e01.webp)

## 反滥用声明

在使用EdgeOne CDN之前，请务必阅读EdgeOne免费套餐使用说明，以下内容来摘自官方文档

:::note{type="warning"}
  1. 我们希望免费套餐接入的群体是个人兴趣爱好开发者，正在打磨 MVP 的技术团队，公益类、教育类等非营利性项目，技术验证阶段的初创网站等愿意遵守规则并反馈产品建议的共建者。
  2. 免费套餐主要提供缓存并加速网页及网站内容的交付，不提供视频或其他大型文件业务（包括但不限于高比例图片、音视频文件，游戏安装包等），您可以通过订阅付费获得视频或其他大型文件业务。
  3. 若您未订阅相关付费服务而分发上述内容（或存在此类合理怀疑），EdgeOne 保留以下权利：
    - 暂停或限制您对 EdgeOne 的访问权限；
    - 限制终端用户通过 EdgeOne 获取您的特定资源；
  4. 当系统监测到高频异常调用、非真实业务场景的持续性资源占用或其他疑似违规行为（如商业滥用、黑灰产行为）时，可能会触发自动防护机制，对异常账户采取限流或功能限制措施。
  5. 若账号处于欠费状态，免费版套餐依然会进入隔离状态，触发站点停用，服务终止。
:::

## 教程

### 开始前需要准备：

1. 腾讯云账号 （国际版或国内版均可）

2. Cloudflare 账号 （需绑定支付方式） 

3. 域名 （建议使用位于[Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat)的的顶级域名）
:::note{type="info"}
腾讯云国际版国内版账号区别：
1. 免费套餐数量： 国际版目前能免费获取3个站点加速套餐，国内版目前只能免费获取1个站点加速套餐。
2. 托管SSL证书： 托管SSL证书需要实名认证，国内用户使用国际版可能无法完成实名认证步骤，建议直接使用EO提供的免费证书。
:::

### 存储桶准备

#### 创建存储桶

登录Cloudflare Dashboard创建存储桶, 位置选择`自动` 并提供位置提示 `亚太地区（APAC）`

![](https://img.sboxm.top/2025/08/89c20cf2d6775b071fc85cd3f27a58f1.webp)

#### 设置存储桶自定域

进入存储桶设置，添加一个托管在Cloudflare 的域名

![](https://img.sboxm.top/2025/08/ee621b8f56a50ae461152ba8afcc53d0.webp)

#### 上传一张图片并测试访问

![](https://img.sboxm.top/2025/08/d44e2ed29db4263d44163fbc4927b42d.webp)

### EdgeOne CDN加速设置

#### 接入域名

进入腾讯云Edgeone 控制台接入域名，并选择免费套餐

![](https://img.sboxm.top/2025/08/1245191a73e1e883e29c14e3866349a8.webp)

选择加速区域和介入模式，已备案域名建议选择`全球可用区`，未备案域名选择`全球可用区（不含中国大陆）`，接入模式可选CNAME接入或NS接入

![](https://img.sboxm.top/2025/08/4e080cf96268cdf42d0b47380e92d094.webp)

按照提示创建TXT记录验证域名所有权

![](https://img.sboxm.top/2025/08/9ee1a0fee4573d2104efb004ea080cc3.webp)

#### 配置CDN加速

1. 域名配置： 加速域名配置， 如（img.yourdomain.com）
2. 回源配置： 指向Cloudflare R2存储桶绑定的域名， 如（r2domain.com），回源HOST头选择`使用源站域名`
3. 规则模板： 选择`不使用模板`


![](https://img.sboxm.top/2025/08/d6e079fb72c074656b95272afd1a54fe.webp)

#### 配置HTTPS

通过域名管理面板配置SSL证书

![](https://img.sboxm.top/2025/08/06a3154450b2a071ee2ed639bb417821.webp)

选择托管证书（需完成实名）或申请免费证书

![](https://img.sboxm.top/2025/08/397018a2c540f66bef46b7ec83f28472.webp)

#### 配置缓存规则

选择`站点加速`中的`规则引擎`, 创建以下规则，随后点击`保存并发布`

![](https://img.sboxm.top/2025/08/4c18fd9725086cc4da3d157e2c7b4b92.webp)

![](https://img.sboxm.top/2025/08/502ba4ce7ae140f21f37607c5422532c.webp)

### 图床客户端配置

#### 安装图床客户端

这里使用Piclist作为图床客户端

::btn[Piclist官网]{link="https://piclist.com/"}

:::note{type="success"}
直链下载地址：

Windows

https://release.piclist.cn/latest/PicList-Setup-2.9.9-ia32.exe

https://release.piclist.cn/latest/PicList-Setup-2.9.9-x64.exe

https://release.piclist.cn/latest/PicList-Setup-2.9.9.exe

https://release.piclist.cn/latest/PicList-2.9.9-x64-portable.exe

Linux

https://release.piclist.cn/latest/PicList-2.9.9.AppImage

https://release.piclist.cn/latest/piclist_2.9.9_amd64.snap

Mac

https://release.piclist.cn/latest/PicList-2.9.9-arm64.dmg

https://release.piclist.cn/latest/PicList-2.9.9-x64.dmg

https://release.piclist.cn/latest/PicList-2.9.9-universal.dmg

:::

#### 为存储桶创建API令牌

进入Cloudflare R2控制台，创建一个Account API令牌

![](https://img.sboxm.top/2025/08/7d60bd5fb8ce18b2151b9a2f6898db9e.webp)

![](https://img.sboxm.top/2025/08/93a878bd99f5309a7b470f020626a7ee.webp)

指定一个存储桶

![](https://img.sboxm.top/2025/08/810ecdc15f4dcf379cab34bcf11ee3e2.webp)

#### 绑定令牌到客户端

打开PicList 选择AWS S3

![](https://img.sboxm.top/2025/08/b3c70855604d85064b60f9d0a73ceeac.webp)

将生成的令牌填入对应的地方

![](https://img.sboxm.top/2025/08/2be9e4696ba31a7b61ce012828ce47fc.webp)

#### 客户端上传设置

选择上传选项卡，设置上传对象为`AWS S3` 后便可上传图片

![](https://img.sboxm.top/2025/08/8c6f0444d1e50d1be1b4eee75efd03cf.webp)

