---
title: 使用Hexo和Github搭建个人博客
tags: 经验分享
cover: 'https://s3.bmp.ovh/imgs/2022/06/25/0e8ba17dc98d4247.png'
abbrlink: 2e566f5
date: 2021-02-08 20:14:55
---
<center><h1>利用Hexo和Github搭建个人博客</h1></center>

### 环境要求

* Windows7~

* Linux Ubuntu

* macOS

### 步骤

#### 下载git

git官网 https://git-scm.com/

Windows 下载地址 https://git-scm.com/download/win

Linux 下载 

`# apt-get install git`

macOS https://git-scm.com/download/mac

![Windows下载截图](https://cdnjson.com/images/2023/03/07/H395a91678e364876acb4d8bf59c463cc6.png)

![Windows下载截图](https://ae01.alicdn.com/kf/Hd8b1072979f04a8fa053e01b7f4d1212w.png)

#### git安装

**正常情况下一直点“NEXT”即可**

或见[图文教程](https://www.cnblogs.com/xueweisuoyong/p/11914045.html)

![Windows安装截图](https://ae01.alicdn.com/kf/Heba3fd2746634c1eb2e86c45e2e9a5733.png)

#### 安装NodeJS

下载地址 https://nodejs.org/zh-cn/

![Windows安装截图](https://ae01.alicdn.com/kf/Hc6177704d7aa47078317e3e32b5a8897b.png)

![Windows安装截图](https://ae01.alicdn.com/kf/H022852bfc430417aa41833279ade8cf7A.png)

#### git使用前配置

**git使用提示：由于git的操作类似于Linux系统，所以无法使用Windows的快捷键对命令进行复制粘贴！！需要复制粘贴请使用鼠标右键菜单**

在合适位置新建一个文件夹来存放你的网站文件

![Windows安装截图](https://ae01.alicdn.com/kf/H73746586dec745189fafcce86ed4314bn.png)

在新建的文件夹里鼠标右键唤出菜单选择

![Windows安装截图](https://cdnjson.com/images/2023/03/07/H4c060a7497494b9d9e86f4015816d518s.png)

安装npm淘宝镜像

`$ npm install -g cnpm --registry=https://registry.npmmirror.com`

![运行结果示例](https://ae01.alicdn.com/kf/H952070e1b43c410088353a8c68ee0e73T.png)

升级npm版本

`npm install -g npm@8.4.1`

![运行结果示例](https://cdnjson.com/images/2023/03/07/H9850e3e3899548ed953991b8600034d6U.png)

绑定GitHub账户

本地设置用户名和链接远程账户

`git config --global user.email"你的Github邮箱"`

例如

`git config --global user.email"123@123.com"`

配置密钥

`ssh-keygen -t rsa -C "你的Github邮箱"`

按照提示找到生成的密钥文件

![运行结果示例](https://cdnjson.com/images/2023/03/07/H8bcb63b8f6d24f61b1f8fd3e2d030ed2u.png)

打开id_rsa.pub,复制里面的key。里面的key是一对看不懂的字符数字组合，不用管他，直接复制；回到github网站，进入Account Settings，左边选择SSH Keys，Add SSH Key。然后把复制的数字粘贴进去。

![运行结果示例](https://cdnjson.com/images/2023/03/07/H658b277f79c94295a5e54cd999ee95ddg.png)

![SSH密钥绑定](https://cdnjson.com/images/2023/03/07/H5b0d3d6dac3440e98feadbafab7422bep.png)

![SSH密钥绑定](https://cdnjson.com/images/2023/03/07/H9816c6cf706a4c048a8d3db7cac04201T.png)

![ssh密钥绑定](https://ae01.alicdn.com/kf/Hbbdddda96078422391486e06001585d26.png)

![ssh密钥绑定](https://ae01.alicdn.com/kf/H38460b14b3594f64ad3da02154ba7f328.png)

验证是否成功，在git bash下输入

![ssh密钥绑定](https://ae01.alicdn.com/kf/Hc6d897a201634b45ab3380350310cf692.png)

#### Hexo安装

hexo官网 https://hexo.io/zh-cn/

在刚刚新建的文件夹里点击鼠标右键，选择git bash here

![hexo安装](https://ae01.alicdn.com/kf/Hf3da84a5cf9b42b4ab83f9aef68772b8L.png)

运行以下命令

`$ npm install hexo-cli -g`

![运行结果](https://ae01.alicdn.com/kf/Hbaf9bac47da54dedb32fbf4c3319ef44L.png)

*****

**至此hexo已经安装完成**

*****

#### Hexo的使用

Hexo已经安装完成，但刚刚新建的文件夹里还没有生成任何文件。现在，开始让Hexo在这个文件夹里生成一个网站

`$ hexo init`

![运行结果](https://ae01.alicdn.com/kf/H1510925f307543f7a74d7c26e5f041bcM.png)

此时，这个文件夹里已经装好了你的网站配置文件

![运行结果](https://cdnjson.com/images/2023/03/07/H6dc4bc81118f419a98b45d05cd8e616cI.png)

#### 用Hexo生成网页

执行命令

`hexo g`

![运行结果](https://cdnjson.com/images/2023/03/07/H6fff6b68020440d7bae499c8c0b966fcg.png)

#### 预览新生成的网站

执行命令

`hexo s`

![运行结果](https://cdnjson.com/images/2023/03/07/H62cb908da2334dc589acfe638a27d921H.png)

访问提示的网址，可以看见网站已经成功生成

![网站截图](https://ae01.alicdn.com/kf/Hc8da3fc4a1b64b69b345420931f745a0k.png)

*****
至此网站已经成功在本地生成，接下来实现将生成的文件上传到Github让所有人都可以看到
*****

#### 绑定Github静态页面仓库

进入你的已经打开GitHub pages的仓库，复制仓库地址

![123](https://cdnjson.com/images/2023/03/07/H6b2f19e9f1254466a2163b22ad5a86ebd.png)

打开刚刚新建的文件夹，找到这个yml文件

![yml修改](https://ae01.alicdn.com/kf/He9f8f3c98f4b4b3a93e872ac971470ddd.png)

将**104行**之后的修改

修改前

![yml修改前](https://cdnjson.com/images/2023/03/07/H3efd4fad9e25494282d371eec7a9ed9c7.png)

**修改后**

![yml修改后](https://ae01.alicdn.com/kf/Hd8c6982dfb544cef9902bfe2e9080ab2O.png)

最后保存,至此仓库已经绑定完成。

##### 将网站同步到github

在存放网站的文件夹里打开git bash

运行以下命令

`hexo d`

等待上传成功，如果上传失败多运行几次上面的命令

*****
访问 你的github用户名.github.io 即可看到你的网站
