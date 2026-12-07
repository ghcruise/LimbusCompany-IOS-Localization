<h1 align="center">LimbusCompany-IOS-Localization</h1>
<p align="center">
  边狱公司 IOS客户端 中文本地化
</p>
<p align="center">
  <a href=https://github.com/ghcruise/LimbusCompany-IOS-Localization/releases/latest><img src="https://img.shields.io/github/v/release/ghcruise/LimbusCompany-IOS-Localization?label=Version&style=for-the-badge" /></a>
  <a href=https://creativecommons.org/licenses/by-nc-sa/4.0><img src="https://img.shields.io/badge/Licence-CC_BY--NC--SA_4.0-blue?style=for-the-badge" /></a>
  <a href="https://t.me/+EqcZfY8aKAo1ZWE1"><img src="https://img.shields.io/badge/Telegram-group-blue?style=for-the-badge&logo=telegram&logoColor=white" /></a>
</p>
<p align="center">
  <a href=https://github.com/ghcruise/LimbusCompany-IOS-Localization><img src="https://img.shields.io/badge/dynamic/json?url=https://red-shadow-a504.ghcruise.workers.dev&query=$.json&label=Game%20Launches&logo=github&color=D4AF37&style=for-the-badge&cacheSeconds=60" /></a>
  <a href=https://github.com/ghcruise/LimbusCompany-IOS-Localization><img src="https://img.shields.io/badge/dynamic/json?url=https://red-shadow-a504.ghcruise.workers.dev&query=$.zip&label=Installs&logo=github&color=C0C0C0&style=for-the-badge&cacheSeconds=60" /></a>
  <a href=https://github.com/ghcruise/LimbusCompany-IOS-Localization><img src="https://img.shields.io/github/stars/ghcruise/LimbusCompany-IOS-Localization?label=Stars&logo=github&color=CD7F32&style=for-the-badge" /></a>
</p>

本文将介绍一种《边狱公司》（Limbus Company）iOS 的客户端汉化方案。   
适用于不想使用**Q公司**、**K公司**、**O公司**、**U公司**等加速器产品，且有其他代理工具的人群   


## 声明
- **前提：有代理工具（如Shadowrocket、Stash、~~Surge~~等）**
  - 如果您所在的地区有通畅的国际互联网连接，可以使用 Shadowrocket(付费) / Nextin(免费) ，无需节点  
  - 墙内无节点用户请直接查看[无节点直连方案](#无节点直连方案)
- 汉化资源来自 [LocalizeLimbusCompany](https://github.com/LocalizeLimbusCompany/LocalizeLimbusCompany)，遵循 [**CC BY-NC-SA 4.0 协议**](https://creativecommons.org/licenses/by-nc-sa/4.0/)   
- 包含彩色渐变战斗气泡
- 关键词彩色高亮
- 剧情故事中的人物名和称号**完全汉化**
- 本项目实现的是对游戏内**日语**替换，因此选择**日语**才可以看到汉化效果。同样地，可以参考下文 [详细原理](#原理简介) 实现对韩语或英语的替换，同样可以达到本项目的效果
- 由于IOS客户端字库限制，本项目在尽可能保留原意的前提下对汉化资源中的部分简体文本进行了替换  


## 原理简介
核心原理是通过 **中间人（Man-in-the-Middle）代理** 拦截游戏 API 返回的数据，并在返回客户端之前进行资源替换，从而实现翻译效果。  

## 使用方法 
###  ！！必需！！ MitM配置 - CA证书安装 —— 以 Shadowrocket 为例
1. 打开Shadowrocket，进入`配置`页面，点击当前使用的规则最右侧的`ⓘ`进入`conf页面`
2. 进入`HTTPS解密`页面，启用`HTTPS解密`
3. 在弹出的证书页面选择`生成新的CA证书`并确认
4. 点击`安装证书`并允许下载描述文件
5. 在设备的`设置`→`通用`→`VPN与设备管理`页面选择下载的描述文件并安装
6. 在设备的`设置`→`通用`→`关于本机`→`证书信任设置`启用对安装证书的完全信任   

[另一份教程 （Shadowrocket）](https://github.com/LOWERTOP/Shadowrocket#https%E8%A7%A3%E5%AF%86)  
  
其他代理工具请参考各自工具的使用方法 **安装证书并开启Mitm**  

---
### 代理软件配置
根据节点和软件情况 **任选其一** 进行安装  

<details>
<summary>有节点/有国际互联网连接</summary>  
  
#### 根据使用的软件，通过下方链接一键导入
- [Shadowrocket 模块](https://proxy-module.voidfissure.de/shadowrocket)  

- [Stash 覆写](https://proxy-module.voidfissure.de/stash)

  > ~~由于作者没有这些代理工具，所以以下链接未经测试~~   
  > 如果无法使用，请在issue中提出或协助改进 
- [Surge 模块](https://proxy-module.voidfissure.de/surge) 

- [Egern 模块](https://proxy-module.voidfissure.de/egern)

- [Loon 插件](https://proxy-module.voidfissure.de/loon)

- [Nextin 重写规则](https://proxy-module.voidfissure.de/nextin)

</details>
   
<details>
<summary>Script-hub安装方式</summary>

#### 如果你安装了 [Script-Hub 模块](https://github.com/Script-Hub-Org/Script-Hub/wiki/%E5%AE%89%E8%A3%85)，则可以点击下方链接一键导入  

- [Shadowrocket 模块](https://api.boxjs.app/shadowrocket/install?module=http%3A%2F%2Fscript.hub%2Ffile%2F_start_%2Fhttps%3A%2F%2Fraw.githubusercontent.com%2Fghcruise%2FLimbusCompany-IOS-Localization%2Frefs%2Fheads%2Fmain%2FLimbusCompanyIOSLocalization.module%2F_end_%2FLimbusCompanyIOSLocalization.sgmodule%3Ftype%3Dsurge-module%26target%3Dshadowrocket-module%26del%3Dtrue%26jqEnabled%3Dtrue)  
  
- [Stash 覆写](https://api.boxjs.app/stash/install-override?url=http%3A%2F%2Fscript.hub%2Ffile%2F_start_%2Fhttps%3A%2F%2Fraw.githubusercontent.com%2Fghcruise%2FLimbusCompany-IOS-Localization%2Frefs%2Fheads%2Fmain%2FLimbusCompanyIOSLocalization.module%2F_end_%2FLimbusCompanyIOSLocalization.stoverride%3Ftype%3Dsurge-module%26target%3Dstash-stoverride%26del%3Dtrue%26jqEnabled%3Dtrue)  
  
- [Surge 模块](https://api.boxjs.app/surge/install-module?url=http%3A%2F%2Fscript.hub%2Ffile%2F_start_%2Fhttps%3A%2F%2Fraw.githubusercontent.com%2Fghcruise%2FLimbusCompany-IOS-Localization%2Frefs%2Fheads%2Fmain%2FLimbusCompanyIOSLocalization.module%2F_end_%2FLimbusCompanyIOSLocalization.sgmodule%3Ftype%3Dsurge-module%26target%3Dsurge-module%26del%3Dtrue%26jqEnabled%3Dtrue&name=)  

- [Loon 插件](https://www.nsloon.com/openloon/import?plugin=http%3A%2F%2Fscript.hub%2Ffile%2F_start_%2Fhttps%3A%2F%2Fraw.githubusercontent.com%2Fghcruise%2FLimbusCompany-IOS-Localization%2Frefs%2Fheads%2Fmain%2FLimbusCompanyIOSLocalization.module%2F_end_%2FLimbusCompanyIOSLocalization.plugin%3Ftype%3Dsurge-module%26target%3Dloon-plugin%26del%3Dtrue%26jqEnabled%3Dtrue)   
</details>
   
#### 无节点直连方案
<details>
<summary>中国大陆地区无节点直连</summary>


不能安装上述的其他模块，否则会失效  
首先完成[证书安装](#必需-mitm配置---ca证书安装--以-shadowrocket-为例)，然后根据使用的软件点击下方链接一件导入

- (付费软件，功能更多)[Shadowrocket 模块](https://proxy-module.voidfissure.de/shadowrocket-direct)   

- ([App Store](https://apps.apple.com/us/app/nextin/id6754002454)免费软件)[Nextin 重写规则](https://proxy-module.voidfissure.de/nextin-direct)
</details>


---
### 启动游戏
确认
- 启用VPN
- 启用上述配置  

资源下载
- **首次进入游戏会提示下载约30Mb资源文件则说明汉化成功**  
- **导入模块后汉化会随本项目自动更新，无需任何手动操作**

## 最后
- 如果你觉得本项目对你有帮助，请帮忙点个 Star，这是对我最好的支持！
- ~~还不是为了自己在手机上玩得舒服，顺手搞的~~
- 对文本或其他方面有建议的可以在 Issue 中提出
- ~~最后还是建了个群~~ 欢迎入群：[Telegram 群组](https://t.me/+EqcZfY8aKAo1ZWE1)  

## 致谢
感谢都市零协会的无私付出:
https://github.com/LocalizeLimbusCompany/LocalizeLimbusCompany

Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
