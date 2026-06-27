# Day4

## 一、任务概览

- 配置基础环境
- 扩展AD架构
- 部署邮箱服务器
- 配置邮箱服务器
- 邮件收发
- 个性化定制邮件服务器
- 定制主题

## 二、实践

### 4.1 配置基础环境

#### 4.1.1 创建一台新的windows server 2019

1. 设置硬件，内存至少12G、cpu 4核、网卡用NAT，和之前任务的LAN区段区分

![image-20260625103803800](assets/Day 4/image-20260625103803800.png)

2. 修改主机名

![image-20260625103102805](assets/Day 4/image-20260625103102805.png)
![image-20260625103243796](assets/Day 4/image-20260625103243796.png)

3. 设置IP

![image-20260625114340646](assets/Day 4/image-20260625114340646.png)
![image-20260625114424596](assets/Day 4/image-20260625114424596.png)

4. 安装域服务

![image-20260625103347121](assets/Day 4/image-20260625103347121.png)
![image-20260625103555660](assets/Day 4/image-20260625103555660.png)

5. 配置域服务

![image-20260625103634312](assets/Day 4/image-20260625103634312.png)
![image-20260625103656063](assets/Day 4/image-20260625103656063.png)
![image-20260625103703396](assets/Day 4/image-20260625103703396.png)
![image-20260625104125720](assets/Day 4/image-20260625104125720.png)
![image-20260625104145372](assets/Day 4/image-20260625104145372.png)
![image-20260625104151540](assets/Day 4/image-20260625104151540.png)
![image-20260625104214772](assets/Day 4/image-20260625104214772.png)
![image-20260625105332751](assets/Day 4/image-20260625105332751.png)

### 4.2 扩展AD架构

#### 4.2.1 下载.ISO exchange 镜像文件，并加载

![image-20260625111118510](assets/Day 4/image-20260625111118510.png)
![image-20260625111242781](assets/Day 4/image-20260625111242781.png)
![image-20260625111656470](assets/Day 4/image-20260625111656470.png)

#### 4.2.2 安装必备组件

1. 将解压好的必备组件文件夹复制进虚拟机

![image-20260625111803708](assets/Day 4/image-20260625111803708.png)

2. 安装net Framework 4.8

![image-20260625111918162](assets/Day 4/image-20260625111918162.png)
![image-20260625111934316](assets/Day 4/image-20260625111934316.png)
![image-20260625112046559](assets/Day 4/image-20260625112046559.png)
![image-20260625112054844](assets/Day 4/image-20260625112054844.png)
![image-20260625112149909](assets/Day 4/image-20260625112149909.png)
![image-20260625112205686](assets/Day 4/image-20260625112205686.png)

3. 安装Visual studio 2012的安装包

![image-20260625112410833](assets/Day 4/image-20260625112410833.png)
![image-20260625112418123](assets/Day 4/image-20260625112418123.png)

4. Visual Studio 2013安装包

![image-20260625112445467](assets/Day 4/image-20260625112445467.png)
![image-20260625112451513](assets/Day 4/image-20260625112451513.png)

5. 安装远程管理工具包（powershell）

![image-20260625112619722](assets/Day 4/image-20260625112619722.png)

6. 扩展AD域

![image-20260625112729947](assets/Day 4/image-20260625112729947.png)
![image-20260625113107308](assets/Day 4/image-20260625113107308.png)

   

7. 准备AD(wx)

![image-20260625113655685](assets/Day 4/image-20260625113655685.png)

8. 准备AD域 wx.com

![image-20260625113731855](assets/Day 4/image-20260625113731855.png)

9. 检验AD扩展是否成功

![image-20260625113915222](assets/Day 4/image-20260625113915222.png)
![image-20260625113949509](assets/Day 4/image-20260625113949509.png)
![image-20260625114010247](assets/Day 4/image-20260625114010247.png)
![image-20260625114032012](assets/Day 4/image-20260625114032012.png)

### 4.3 部署邮箱服务器

#### 4.3.1 新增所需的 Lync Server Skype Server 元件

1. 在 Windows PowerShell 中执行下列命令，安裝 Server Media

```powershell
Install-WindowsFeature Server-Media-Foundation
```

![image-20260625114719524](assets/Day 4/image-20260625114719524.png)

2. 安裝 Unified Communications Managed API 4.0

![image-20260625114810933](assets/Day 4/image-20260625114810933.png)
![image-20260625114831563](assets/Day 4/image-20260625114831563.png)
![image-20260625114853205](assets/Day 4/image-20260625114853205.png)
![image-20260625114950427](assets/Day 4/image-20260625114950427.png)
![image-20260625114959062](assets/Day 4/image-20260625114959062.png)

#### 4.3.2 安装 Windows 组件

```powershell
Install-WindowsFeature Server-Media-Foundation, NET-Framework-45-Features, RPC-over-HTTP-proxy, RSAT-Clustering, RSAT-Clustering-CmdInterface, RSAT-Clustering-Mgmt, RSAT-Clustering-PowerShell, WAS-Process-Model, Web-Asp-Net45, Web-Basic-Auth, Web-Client-Auth, Web-Digest-Auth, Web-Dir-Browsing, Web-Dyn-Compression, Web-Http-Errors, Web-Http-Logging, Web-Http-Redirect, Web-Http-Tracing, Web-ISAPI-Ext, Web-ISAPI-Filter, Web-Lgcy-Mgmt-Console, Web-Metabase, Web-Mgmt-Console, Web-Mgmt-Service, Web-Net-Ext45, Web-Request-Monitor, Web-Server, Web-Stat-Compression, Web-Static-Content, Web-Windows-Auth, Web-WMI, Windows-Identity-Foundation, RSAT-ADDS
```

![image-20260625115549606](assets/Day 4/image-20260625115549606.png)

#### 4.3.3 安装邮箱服务器

1. 使用命令行进行安装，在D盘打开powershell

![image-20260625121156262](assets/Day 4/image-20260625121156262.png)

2. 无人干预命令行部署，打开PowerShell命令行，使用命令如下格式

```powershell
./Setup.exe /IAcceptExchangeServerLicenseTerms /Mode:Install /Roles:Mailbox /on:wx
```

![image-20260625131224403](assets/Day 4/image-20260625131224403.png)

#### 4.3.4 Exchange邮箱服务器安装成功的检测

1. 打开Exchange Management Shell 命令提示窗口，运行以下命令

```powershell
Get-ExchangeServer
```

![image-20260625132138121](assets/Day 4/image-20260625132138121.png)
![image-20260625132210524](assets/Day 4/image-20260625132210524.png)

2. 如果Exchange邮箱服务器命名为：DC，则运行以下命令

```powershell
Get-ExchangeServer -Identity DC | Format-List
```

![image-20260625132432631](assets/Day 4/image-20260625132432631.png)

3. 检查Exchange 安装报表，报表路径为：C:\ExchangeSetupLogs\ExchangeSetup.log，查看安装报表

![image-20260625132604570](assets/Day 4/image-20260625132604570.png)
![image-20260625132639162](assets/Day 4/image-20260625132639162.png)

4. 检测Exchange是否正常工作，输入命令：

```powershell
Test-ServiceHealth
```

![image-20260625132733324](assets/Day 4/image-20260625132733324.png)

#### 4.3.5 登录Exchange管理中心

1. 用IP地址访问打开浏览器 输入：IP地址/ecp

```http
192.168.7.50/ecp
```

![image-20260625134448885](assets/Day 4/image-20260625134448885.png)
![image-20260625134524029](assets/Day 4/image-20260625134524029.png)
![image-20260625134545928](assets/Day 4/image-20260625134545928.png)
![image-20260625134627026](assets/Day 4/image-20260625134627026.png)
![image-20260625134748835](assets/Day 4/image-20260625134748835.png)
![image-20260625134831261](assets/Day 4/image-20260625134831261.png)
![image-20260625134911193](assets/Day 4/image-20260625134911193.png)

2. 用域名访问打开浏览器 输入：域名/ecp

```http
dc.wx.com/ecp
```

![image-20260625135336122](assets/Day 4/image-20260625135336122.png)
![image-20260625135400235](assets/Day 4/image-20260625135400235.png)
![image-20260625135417064](assets/Day 4/image-20260625135417064.png)
![image-20260625135439542](assets/Day 4/image-20260625135439542.png)
![image-20260625135450511](assets/Day 4/image-20260625135450511.png)

#### 4.3.6 添加新用户

![image-20260625135520476](assets/Day 4/image-20260625135520476.png)
![image-20260625135720219](assets/Day 4/image-20260625135720219.png)
![image-20260625140120294](assets/Day 4/image-20260625140120294.png)

### 4.4 配置邮箱服务器

#### 4.4.1 设置发送连接器

![image-20260625140811525](assets/Day 4/image-20260625140811525.png)
![image-20260625140835018](assets/Day 4/image-20260625140835018.png)
![image-20260625141023172](assets/Day 4/image-20260625141023172.png)
![image-20260625141202477](assets/Day 4/image-20260625141202477.png)
![image-20260625141219244](assets/Day 4/image-20260625141219244.png)

#### 4.4.2 设置接受的域

![image-20260625141344476](assets/Day 4/image-20260625141344476.png)
![image-20260625141530812](assets/Day 4/image-20260625141530812.png)
![image-20260625141555541](assets/Day 4/image-20260625141555541.png)

#### 4.4.3 设置电子邮箱地址策略

![image-20260625142128563](assets/Day 4/image-20260625142128563.png)
![image-20260625142211092](assets/Day 4/image-20260625142211092.png)
![image-20260625142229873](assets/Day 4/image-20260625142229873.png)
![image-20260625142340722](assets/Day 4/image-20260625142340722.png)

### 4.5 登录邮箱，邮件的收发

1. 浏览器地址栏输入，域名/owa

```http
https://dc.wx.com/owa
```

![image-20260625143213302](assets/Day 4/image-20260625143213302.png)
![image-20260625143355209](assets/Day 4/image-20260625143355209.png)

2. 新建电子邮件并发送

![image-20260625143500177](assets/Day 4/image-20260625143500177.png)
![image-20260625143743010](assets/Day 4/image-20260625143743010.png)
![image-20260625143808801](assets/Day 4/image-20260625143808801.png)

3. 登录bcbd@mail.wx.com邮箱

![image-20260625144303860](assets/Day 4/image-20260625144303860.png)
![image-20260625152703256](assets/Day 4/image-20260625152703256.png)
![image-20260625152726315](assets/Day 4/image-20260625152726315.png)
![image-20260625152736892](assets/Day 4/image-20260625152736892.png)

### 4.6 设置域名访问邮箱

#### 4.6.1 设置 DNS ，建立反向查找

![image-20260625153021372](assets/Day 4/image-20260625153021372.png)
![image-20260625153045352](assets/Day 4/image-20260625153045352.png)
![image-20260625153100691](assets/Day 4/image-20260625153100691.png)
![image-20260625153308166](assets/Day 4/image-20260625153308166.png)

#### 4.6.2 设置邮箱服务器的访问域名

![image-20260625153336937](assets/Day 4/image-20260625153336937.png)
![image-20260625153457334](assets/Day 4/image-20260625153457334.png)
![image-20260625153457335](assets/Day 4/image-20260625153457335.png)
![image-20260625153550730](assets/Day 4/image-20260625153550730.png)
![image-20260625153629208](assets/Day 4/image-20260625153629208.png)
![image-20260625153706509](assets/Day 4/image-20260625153706509.png)

### 4.7 设置主题

![image-20260625154209972](assets/Day 4/image-20260625154209972.png)
![image-20260625154242688](assets/Day 4/image-20260625154242688.png)

### 4.8 个性化定制邮箱服务器

#### 4.8.1 资源准备

1. 浏览器打开深信大官网，在网页右侧的快速链接打开信息服务

```http
www.suit-sz.edu.cn
```

![image-20260625154950834](assets/Day 4/image-20260625154950834.png)

2. 下载视觉识别系统手册压缩包

![image-20260625155213811](assets/Day 4/image-20260625155213811.png)

3. 解压后可以得到深信大的LOGO

![image-20260625155641870](assets/Day 4/image-20260625155641870.png)

4. 在网站按F12打开 开发者工具，选择 `图像` 资源，过滤框输入 `.ico`，另存这个网页标签图标

![image-20260625171039048](assets/Day 4/image-20260625171039048.png)

#### 4.8.2 Exchange 管理中心的定制

修改前：

![image-20260625160351650](assets/Day 4/image-20260625160351650.png)

1. 修改界面颜色，路径使用 记事本 打开文件 ```%ExchangeInstallPath%FrontEnd\HttpProxy\owa\auth\<ExchangeVersion>\themes\resources\logon.css```

![image-20260625160753543](assets/Day 4/image-20260625160753543.png)
![image-20260625160945112](assets/Day 4/image-20260625160945112.png)
![image-20260625161814396](assets/Day 4/image-20260625161814396.png)

2. 在 logon.css 文件中，将默认蓝色值 #0072c6替换为您想要使用的 HTML RGB 值。完成后，保存并关闭文件。

![image-20260625162132774](assets/Day 4/image-20260625162132774.png)

修改后：

![image-20260625162428152](assets/Day 4/image-20260625162428152.png)
![image-20260625162500104](assets/Day 4/image-20260625162500104.png)

3. 修改左侧LOGO，文件名为 `olk_logo_white.png`,打开属性查看分辨率

![image-20260625163203488](assets/Day 4/image-20260625163203488.png)

4. 调整新LOGO的大小

![image-20260625163114554](assets/Day 4/image-20260625163114554.png)
![image-20260625163446283](assets/Day 4/image-20260625163446283.png)

5. 重命名后复制到邮件服务器的目录（可以将原本的先备份文件名+.bak）

![image-20260625163744949](assets/Day 4/image-20260625163744949.png)
![image-20260625163944958](assets/Day 4/image-20260625163944958.png)
![image-20260625164006831](assets/Day 4/image-20260625164006831.png)

6. 修改登录箭头图标

![image-20260625164646976](assets/Day 4/image-20260625164646976.png)
![image-20260625164717894](assets/Day 4/image-20260625164717894.png)

7. 修改网页标签图标，将深信大网站的网页标签图标复制到目录

![image-20260625165432364](assets/Day 4/image-20260625165432364.png)
![image-20260625205543229](assets/Day 4/image-20260625165432365.png)

#### 4.8.3 OWA登录界面的定制

![image-20260625165904058](assets/Day 4/image-20260625165904058.png)
![image-20260625170021816](assets/Day 4/image-20260625170021816.png)
![image-20260625170055482](assets/Day 4/image-20260625170055482.png)
![image-20260625170136920](assets/Day 4/image-20260625170136920.png)
![image-20260625170151811](assets/Day 4/image-20260625170151811.png)

### 4.9 定制主题

#### 4.9.1 创建主题文件夹

1. 文件夹打开主题存放目录 ```C:\Program Files\Microsoft\Exchange Server\V15\ClientAccess\Owa\prem\15.2.196.0\resources\themes```

![image-20260625171855551](assets/Day 4/image-20260625171855551.png)

2. 复制一个主题目录并改名为 `suit`

![image-20260625172145183](assets/Day 4/image-20260625172145183.png)
![image-20260625172156456](assets/Day 4/image-20260625172156456.png)

3. 修改主题信息文件

![image-20260625172318424](assets/Day 4/image-20260625172318424.png)

4. 进入 images/0 文件夹，个性化修改两个png图片，复制这两个文件到images/rtl 文件夹中

![image-20260625172748332](assets/Day 4/image-20260625172748332.png)
![image-20260625172959398](assets/Day 4/image-20260625172959398.png)
![image-20260625173053684](assets/Day 4/image-20260625173053684.png)
![image-20260625205353598](assets/Day 4/image-20260625205353598.png)

5. 更改定制主题

![image-20260625205804892](assets/Day 4/image-20260625205804892.png)
