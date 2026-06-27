<div align="center">
<br><br><br><br>
<p style="font-size:40px;font-weight:bold;text-align:center;">
Windows服务器管理实训
</p>
<p style="font-size:28px;text-align:center;">
实践记录
</p>
<br><br><br><br><br>

<table>
<tr>
<td align="right"><b>学号：</b></td>
<td>2403010107</td>
</tr>
<tr>
<td align="right"><b>姓名：</b></td>
<td>温鑫</td>
</tr>
<tr>
<td align="right"><b>班级：</b></td>
<td>24计算机应用3-1班</td>
</tr>
<tr>
<td align="right"><b>专业：</b></td>
<td>计算机应用技术</td>
</tr>
<tr>
<td align="right"><b>指导教师：</b></td>
<td>刘星明</td>
</tr>
</table>
<br><br><br>

<p style="font-size:20px;text-align:center;">
2026 年 06 月 26 日
</p>

</div>

<div style="page-break-after: always;"></div>


# 目录

[toc]

# Day 1

## 一、任务概览

- 实践平台环境搭建
- 域控制器
- 用户管理
- 组策略 I

## 二、网络拓扑

```mermaid
graph TD
    LSW1["<b>LSW1</b><br/><b>IP：</b>192.168.7.2"]

    DC["<b>DC</b><br/><b>主机名：</b>wx01<br/><b>IP：</b>192.168.7.10/24"]
    SDC["<b>SDC</b><br/><b>主机名：</b>wx02<br/><b>IP：</b>192.168.7.20/24"]
    Client["<b>Client</b><br/><b>主机名：</b>wx03<br/><b>IP：</b>192.168.7.30/24"]

    LSW1 --- DC
    LSW1 --- SDC
    LSW1 --- Client
```

## 三、实践

### 1.1 实验平台环境搭建

#### 1.1.1 下载系统镜像

- 网站：[MSDN, 我告诉你 - 做一个安静的工具站](https://msdn.itellyou.cn/)

- 镜像（下载x64版本）

  1. Windows server2019.iso

![image-20260623143032542](assets/Day 1/image-20260623143032542.png)

  2. win10.iso文件

![image-20260623143039207](assets/Day 1/image-20260623143039207.png)

- 迅雷下载

#### 1.1.2 搭建虚拟环境

- 搭建虚拟机1台windows server 2019, 1台win10

- 完整克隆windows server2019, 更改SID码。

![image-20260623143113484](assets/Day 1/image-20260623143113484.png)
![image-20260623143118532](assets/Day 1/image-20260623143118532.png)
![image-20260623143123546](assets/Day 1/image-20260623143123546.png)

- 修改计算机名称wx01, wx02, win10-wx.设置IP地址：192.168.7.XX，子网掩码，DNS。

![image-20260623143130887](assets/Day 1/image-20260623143130887.png)
![image-20260623143135941](assets/Day 1/image-20260623143135941.png)
![image-20260623143143953](assets/Day 1/image-20260623143143953.png)

### 1.2 域控制器

- 部署域控制器，并检查域控制器是否部署成功。

![image-20260623143220273](assets/Day 1/image-20260623143220273.png)
- 部署辅助域控制器，并检查辅助域控制部署成功。

![image-20260623143225002](assets/Day 1/image-20260623143225002.png)
- Win10 加入域。

![image-20260623143229838](assets/Day 1/image-20260623143229838.png)

### 1.3 用户管理

#### 1.3.1 创建组织单位

![image-20260623143250275](assets/Day 1/image-20260623143250275.png)

#### 1.3.2 新建用户，删除用户，更改用户密码、禁用账户

1. 创建用户

![image-20260623143506308](assets/Day 1/image-20260623143506308.png)
![image-20260623143608481](assets/Day 1/image-20260623143608481.png)

2. 新用户登录域，需要进行界面初始化

![image-20260623143920714](assets/Day 1/image-20260623143920714.png)
![image-20260623143950871](assets/Day 1/image-20260623143950871.png)

3. 删除组织单位（防止意外删除）

![image-20260623144218073](assets/Day 1/image-20260623144218073.png)
![image-20260623144221391](assets/Day 1/image-20260623144221391.png)

####  1.3.3 批量添加用户

- 方法1：

  1. 添加组织单位（人事部，销售部，财务部，维护部）

![image-20260623144323921](assets/Day 1/image-20260623144323921.png)

  2. 建立文件

![image-20260623144326730](assets/Day 1/image-20260623144326730.png)

  3. Csvde -i -f file批量导入用户

![image-20260623144329224](assets/Day 1/image-20260623144329224.png)

  4. 查验
     

![image-20260623144348071](assets/Day 1/image-20260623144348071.png)
![image-20260623144352098](assets/Day 1/image-20260623144352098.png)
![image-20260623144357644](assets/Day 1/image-20260623144357644.png)
![image-20260623144406088](assets/Day 1/image-20260623144406088.png)

- 方法2：

  1. 添加组织单位
     

![image-20260623144506035](assets/Day 1/image-20260623144506035.png)

  2. 录入信息
     

![image-20260623144520404](assets/Day 1/image-20260623144520404.png)

  3. 命令行导入

     ```powershell
     for /f "skip=1 tokens=1-10 delims=," %a in (sanguo3.csv) do dsadd user "cn=%a,ou=%e,ou=%f,dc=wx,dc=com" -upn %b@wx.com -samid %b -pwd %c -fn %d -ln "" -dept %e -office %g -tel %h -title %i -email %j -mustchpwd yes -disabled no
     ```

![image-20260623144524107](assets/Day 1/image-20260623144524107.png)

  4. 查验

![image-20260623144528932](assets/Day 1/image-20260623144528932.png)

### 1.4 组策略 I

#### 1.4.1 了解组策略

- Default Domain Policy：影响所有的计算机和用户。
- Default Domain Controller Policy：影响组织单位 Domain Controller （域控制器）

![image-20260623144631898](assets/Day 1/image-20260623144631898.png)

#### 1.4.2 人事部创建两个组策略

- 配置禁用“注销”

![image-20260623144645888](assets/Day 1/image-20260623144645888.png)
![image-20260623144717575](assets/Day 1/image-20260623144717575.png)
![image-20260623144720864](assets/Day 1/image-20260623144720864.png)

  > 用户配置 > 策略 > 管理模板 > “开始”菜单和任务栏 > 删除“开始“菜单上的”注销“

- 配置禁用“所有程序列表”

![image-20260623144753010](assets/Day 1/image-20260623144753010.png)
![image-20260623144758181](assets/Day 1/image-20260623144758181.png)

  > 用户配置 > 策略 > 管理模板 > “开始”菜单和任务栏 > 从“开始“菜单中删除”所有程序“列表

![image-20260623144841480](assets/Day 1/image-20260623144841480.png)

#### 1.4.3 允许用户登录域控

![image-20260623144904465](assets/Day 1/image-20260623144904465.png)
![image-20260623144909787](assets/Day 1/image-20260623144909787.png)
![image-20260623144926337](assets/Day 1/image-20260623144926337.png)
![image-20260623144931154](assets/Day 1/image-20260623144931154.png)

> Gpupdate /force 更新组策略，验证组策略设置成功

#### 1.4.4 验证

- zhangsan登录域控

![image-20260623145016019](assets/Day 1/image-20260623145016019.png)

- 人事部账户删除开始菜单的注销和所有程序

  1. 启用一个人事部的账户

![image-20260623145021680](assets/Day 1/image-20260623145021680.png)

![image-20260623145025972](assets/Day 1/image-20260623145025972.png)

![image-20260623145028480](assets/Day 1/image-20260623145028480.png)

  2. 在win10登录该账户

![image-20260623145034319](assets/Day 1/image-20260623145034319.png)

  3. 查看开始菜单
     ![image-20260623145045440](assets/Day 1/image-20260623145045440.png)

     



# Day 2

## 一、任务概览

- 组策略管理 II
- DHCP
- DNS
- Web

## 二、实践

### 2.1 组策略管理 II

1. 显示用户的登录信息

![image-20260623142625023](assets/Day 2/image-20260623142625023.png)
![image-20260623142635470](assets/Day 2/image-20260623142635470.png)
![image-20260623142652132](assets/Day 2/image-20260623142652132.png)

2. 设置背景图片

   共享图片路径（**共享或者能访问**）

![image-20260623142702185](assets/Day 2/image-20260623142702185.png)
![image-20260623142706950](assets/Day 2/image-20260623142706950.png)
![image-20260623142741425](assets/Day 2/image-20260623142741425.png)
![image-20260623142749689](assets/Day 2/image-20260623142749689.png)
![image-20260623142827529](assets/Day 2/image-20260623142827529.png)
![image-20260623142835691](assets/Day 2/image-20260623142835691.png)
![image-20260623142909223](assets/Day 2/image-20260623142909223.png)
![image-20260623142916568](assets/Day 2/image-20260623142916568.png)
![image-20260623145318551](assets/Day 2/image-20260623145318551.png)

   验证：登录win10进行验证

![image-20260623145336949](assets/Day 2/image-20260623145336949.png)

3. 登录脚本测试（注销脚本）

![image-20260623145521559](assets/Day 2/image-20260623145521559.png)
![image-20260623150656519](assets/Day 2/image-20260623150656519.png)
![image-20260623150837680](assets/Day 2/image-20260623150837680.png)

   验证：登录win10进行验证

![image-20260623151126383](assets/Day 2/image-20260623151126383.png)

4. 软件部署

![image-20260623151435813](assets/Day 2/image-20260623151435813.png)

   1. 软件发布

      用户配置 > 策略 > 软件设置 > 软件安装 > 新建 > 数据包

![image-20260623152529973](assets/Day 2/image-20260623152529973.png)
![image-20260623152655123](assets/Day 2/image-20260623152655123.png)
![image-20260623152748089](assets/Day 2/image-20260623152748089.png)
![image-20260623152757901](assets/Day 2/image-20260623152757901.png)
![image-20260623153412109](assets/Day 2/image-20260623153412109.png)

   2. 软件分配

![image-20260623154527318](assets/Day 2/image-20260623154527318.png)
![image-20260623154749909](assets/Day 2/image-20260623154749909.png)
![image-20260623160849191](assets/Day 2/image-20260623160849191.png)

   3. 软件升级
      选择要升级的数据包

![image-20260623161237246](assets/Day 2/image-20260623161237246.png)
![image-20260623161352659](assets/Day 2/image-20260623161352659.png)
![image-20260623161521370](assets/Day 2/image-20260623161521370.png)
![image-20260623162453535](assets/Day 2/image-20260623162453535.png)

5. 关闭系统

   确定哪些在本地登录到计算机的用户可以使用关机命令关闭操作系统。

![image-20260624085144440](assets/Day 2/image-20260624085144440.png)

6. 更改系统时间

   确定哪些用户和组可以更改计算机内部时钟上的日期和时间。

![image-20260624085229179](assets/Day 2/image-20260624085229179.png)

7. 允许本地登录

   确定哪些用户可以登录到该计算机。

![image-20260624085353916](assets/Day 2/image-20260624085353916.png)

8. 从网络访问计算机

   默认情况下任何用户都可以从网络访问计算机，可以根据实际需要撤销某用户或某组账户从网络访问计算机的权限

![image-20260624085840988](assets/Day 2/image-20260624085840988.png)

9. 拒绝从网络访问这台计算机

   如果某些用户只在本地使用，不允许其通过网络访问此计算机，就可以再此策略的设置中加入该用户

![image-20260624090036825](assets/Day 2/image-20260624090036825.png)

10. 从远程系统强制关机

![image-20260624090114564](assets/Day 2/image-20260624090114564.png)

> 5~10：计算机配置 > 策略 > Windows设置 > 安全设置 > 本地策略 > 用户权限分配

### 2.2 DHCP

#### 2.2.1 网络拓扑图

```mermaid
graph TD
    DC["<b>DC</b><br/><b>主机名：</b>wx01<br/><b>LAN1 IP：</b>192.168.7.10/24"]
    Client["<b>Client</b><br/><b>主机名：</b>wx03<br/><b>LAN1 IP：</b>自动获取<br/><b>DNS：</b>192.168.7.10"]
    
	DC---Client
```

#### 2.2.1 环境配置

DC1：
![image-20260624093647017](assets/Day 2/image-20260624093647017.png)
![image-20260624095127170](assets/Day 2/image-20260624095127170.png)

Client：
![image-20260624094129284](assets/Day 2/image-20260624094129284.png)

#### 2.2.3 DC安装DHCP服务

![image-20260624095546048](assets/Day 2/image-20260624095546048.png)
![image-20260624095732759](assets/Day 2/image-20260624095732759.png)
![image-20260624095817590](assets/Day 2/image-20260624095817590.png)
![image-20260624095854968](assets/Day 2/image-20260624095854968.png)
![image-20260624095928617](assets/Day 2/image-20260624095928617.png)
![image-20260624095939991](assets/Day 2/image-20260624095939991.png)

#### 2.2.4 新建作用域

![image-20260624100102540](assets/Day 2/image-20260624100102540.png)
![image-20260624100254762](assets/Day 2/image-20260624100254762.png)
![image-20260624100402259](assets/Day 2/image-20260624100402259.png)
![image-20260624100525022](assets/Day 2/image-20260624100525022.png)
![image-20260624100828585](assets/Day 2/image-20260624100828585.png)
![image-20260624100906140](assets/Day 2/image-20260624100906140.png)

#### 2.2.5 Client网卡设为自动获取

![image-20260624102326182](assets/Day 2/image-20260624102326182.png)
![image-20260624102411377](assets/Day 2/image-20260624102411377.png)

### 2.3 DHCP 中继代理

#### 2.3.1 网络拓扑图

```mermaid
graph TD
    DC["<b>DC</b><br/><b>主机名：</b>wx01<br/><b>LAN1 IP：</b>192.168.7.10/24</br><b>GW：</b>192.168.7.20"]
    SDC["<b>SDC</b><br/><b>主机名：</b>wx02<br/><b>LAN1 IP：</b>192.168.7.20/24<br/><b>LAN2 IP：</b>192.168.8.20/24"]
    Client["<b>Client</b><br/><b>主机名：</b>wx03<br/><b>LAN2 IP：</b>自动获取"]

    SDC --- DC
    SDC --- Client
```

#### 2.3.2 环境配置

DC：

![image-20260624105538611](assets/Day 2/image-20260624105538611.png)
![image-20260624105205929](assets/Day 2/image-20260624105205929.png)

SDC：

![image-20260624104123051](assets/Day 2/image-20260624104123051.png)
![image-20260624104521888](assets/Day 2/image-20260624104521888.png)
![image-20260624110405443](assets/Day 2/image-20260624110405443.png)

Client：

![image-20260624104600674](assets/Day 2/image-20260624104600674.png)
![image-20260624110901231](assets/Day 2/image-20260624110901231.png)

#### 2.3.3 SDC安装远程访问

![image-20260624111803267](assets/Day 2/image-20260624111803267.png)
![image-20260624111954563](assets/Day 2/image-20260624111954563.png)
![image-20260624112207665](assets/Day 2/image-20260624112207665.png)

#### 2.3.4 配置远程访问

![image-20260624112330919](assets/Day 2/image-20260624112330919.png)
![image-20260624112430672](assets/Day 2/image-20260624112430672.png)
![image-20260624112452350](assets/Day 2/image-20260624112452350.png)
![image-20260624112507718](assets/Day 2/image-20260624112507718.png)
![image-20260624112651314](assets/Day 2/image-20260624112651314.png)
![image-20260624112806174](assets/Day 2/image-20260624112806174.png)
![image-20260624112827067](assets/Day 2/image-20260624112827067.png)
![image-20260624112932921](assets/Day 2/image-20260624112932921.png)
![image-20260624113006677](assets/Day 2/image-20260624113006677.png)
![image-20260624113026219](assets/Day 2/image-20260624113026219.png)
![image-20260624113039302](assets/Day 2/image-20260624113039302.png)

#### 2.3.5 DHCP服务器新建作用域

![image-20260624121333869](assets/Day 2/image-20260624121333869.png)
![image-20260624121424285](assets/Day 2/image-20260624121424285.png)
![image-20260624121737360](assets/Day 2/image-20260624121737360.png)
![image-20260624121839805](assets/Day 2/image-20260624121839805.png)

#### 2.3.6 SDC查看DHCP 中继代理

![image-20260624123123594](assets/Day 2/image-20260624123123594.png)

#### 2.3.7 Client测试：

![image-20260624121944028](assets/Day 2/image-20260624121944028.png)

### 2.4 DNS

#### 2.4.1 DNS安装

![image-20260624123627401](assets/Day 2/image-20260624123627401.png)

#### 2.4.2 配置DNS

1. 新建主区域

![image-20260624125948081](assets/Day 2/image-20260624125948081.png)
![image-20260624130041031](assets/Day 2/image-20260624130041031.png)
![image-20260624130112817](assets/Day 2/image-20260624130112817.png)

2. 新建主机A记录，ftp，mail, 别名，MX

![image-20260624130241294](assets/Day 2/image-20260624130241294.png)
![image-20260624130316836](assets/Day 2/image-20260624130316836.png)
![image-20260624130344740](assets/Day 2/image-20260624130344740.png)
![image-20260624130403963](assets/Day 2/image-20260624130403963.png)
![image-20260624130746060](assets/Day 2/image-20260624130746060.png)
![image-20260624131004604](assets/Day 2/image-20260624131004604.png)
![image-20260624131236308](assets/Day 2/image-20260624131236308.png)
![image-20260624131247389](assets/Day 2/image-20260624131247389.png)

3. 新建反向查找，添加指针

![image-20260624131458593](assets/Day 2/image-20260624131458593.png)
![image-20260624131540445](assets/Day 2/image-20260624131540445.png)
![image-20260624131554096](assets/Day 2/image-20260624131554096.png)
![image-20260624131640690](assets/Day 2/image-20260624131640690.png)
![image-20260624131739010](assets/Day 2/image-20260624131739010.png)
![image-20260624131753170](assets/Day 2/image-20260624131753170.png)
![image-20260624132021140](assets/Day 2/image-20260624132021140.png)

#### 2.4.3 DNS委派

1. SDC新建正向查找域 sz.sziit.edu.cn

![image-20260624134702640](assets/Day 2/image-20260624134702640.png)
![image-20260624134714575](assets/Day 2/image-20260624134714575.png)
![image-20260624134738998](assets/Day 2/image-20260624134738998.png)

2. sz.sziit.edu.cn区域新建主机 ftp、www、mail

![image-20260624135021052](assets/Day 2/image-20260624135021052.png)

3. DC在sziit.edu.cn区域中新建委派

![image-20260624132306569](assets/Day 2/image-20260624132306569.png)

4. 指定委派的域sz.sziit.edu.cn

![image-20260624132353022](assets/Day 2/image-20260624132353022.png)

5. 添加DNS服务器SDC的IP

![image-20260624133448329](assets/Day 2/image-20260624133448329.png)
![image-20260624135330964](assets/Day 2/image-20260624135330964.png)
![image-20260624135407948](assets/Day 2/image-20260624135407948.png)

6. DC解析委派区域的域名和反向解析IP

![image-20260624135905971](assets/Day 2/image-20260624135905971.png)

### 2.5 Web

#### 2.5.1 DC安装 Web IIS

![image-20260624143432821](assets/Day 2/image-20260624143432821.png)
![image-20260624143555476](assets/Day 2/image-20260624143555476.png)
![image-20260624143648132](assets/Day 2/image-20260624143648132.png)

#### 2.5.2 Web IIS安装成功的检验

1. Web IIS 能否正常打开

![image-20260624144442349](assets/Day 2/image-20260624144442349.png)
![image-20260624144507147](assets/Day 2/image-20260624144507147.png)

2. 访问 127.0.0.1能否正常访问

![image-20260624144604909](assets/Day 2/image-20260624144604909.png)

#### 2.5.3 创建网站目录和网站文件

![image-20260624150141424](assets/Day 2/image-20260624150141424.png)

#### 2.5.4 添加多IP

![image-20260624150911168](assets/Day 2/image-20260624150911168.png)

#### 2.5.5 wx.com区域新建域名解析

![image-20260624152010919](assets/Day 2/image-20260624152010919.png)
![image-20260624152111797](assets/Day 2/image-20260624152111797.png)
![image-20260624152132067](assets/Day 2/image-20260624152132067.png)
![image-20260624152205155](assets/Day 2/image-20260624152205155.png)

#### 2.5.6 IIS创建网站

1. 添加多网站绑定IP

![image-20260624150311934](assets/Day 2/image-20260624150311934.png)
![image-20260624154850919](assets/Day 2/image-20260624154850919.png)
![image-20260624154926699](assets/Day 2/image-20260624154926699.png)
![image-20260624154955106](assets/Day 2/image-20260624154955106.png)
![image-20260624155011320](assets/Day 2/image-20260624155011320.png)

2. 添加”默认文档”，把目标网页添加到默认文档中

![image-20260624155053652](assets/Day 2/image-20260624155053652.png)
![image-20260624155136144](assets/Day 2/image-20260624155136144.png)
![image-20260624155254744](assets/Day 2/image-20260624155254744.png)
![image-20260624155290948](assets/Day 2/image-20260624155290948.png)

3. 利用IP访问网站：

![image-20260624155711997](assets/Day 2/image-20260624155711997.png)

#### 2.5.7 网站绑定主机名

1. 添加绑定

![image-20260624160005645](assets/Day 2/image-20260624160005645.png)
![image-20260624160207376](assets/Day 2/image-20260624160207376.png)
![image-20260624160233731](assets/Day 2/image-20260624160233731.png)

2. 域名访问网站

![image-20260624160509081](assets/Day 2/image-20260624160509081.png)

#### 2.5.8 网站绑定端口

1. 添加绑定

![image-20260624161517711](assets/Day 2/image-20260624161517711.png)

2. 利用端口访问网站

![image-20260624161623759](assets/Day 2/image-20260624161623759.png)




   # Day3

## 一、任务概览

- CA 证书
- VPN

## 二、实践

### 3.1 CA 证书

#### 3.1.1 安装、配置证书服务

1. 安装证书服务

![image-20260624184952655](assets/Day 3/image-20260624184952655.png)
![image-20260624224809031](assets/Day 3/image-20260624224809031.png)
![image-20260624225305636](assets/Day 3/image-20260624225305636.png)

2. 配置证书服务

![image-20260624225402147](assets/Day 3/image-20260624225402147.png)
![image-20260624225439398](assets/Day 3/image-20260624225439398.png)
![image-20260624225505069](assets/Day 3/image-20260624225505069.png)
![image-20260624225513752](assets/Day 3/image-20260624225513752.png)
![image-20260624225657823](assets/Day 3/image-20260624225657823.png)
![image-20260624225720322](assets/Day 3/image-20260624225720322.png)

#### 3.1.2 下载、安装证书

1. IIS打开证书颁发注册网站

![image-20260624230159047](assets/Day 3/image-20260624230159047.png)

2. 下载证书、证书链

![image-20260624231517053](assets/Day 3/image-20260624231517053.png)
![image-20260624231558676](assets/Day 3/image-20260624231558676.png)

3. 安装证书

![image-20260624231758750](assets/Day 3/image-20260624231758750.png)
![image-20260624231821452](assets/Day 3/image-20260624231821452.png)
![image-20260624231829263](assets/Day 3/image-20260624231829263.png)
![image-20260624231850276](assets/Day 3/image-20260624231850276.png)
![image-20260624231929665](assets/Day 3/image-20260624231929665.png)

#### 3.1.3 查看证书是否安装成功

1. 打开mmc管理控制台

![image-20260624233836870](assets/Day 3/image-20260624233836870.png)

2. 添加管理单元

![image-20260624235738295](assets/Day 3/image-20260624235738295.png)
![image-20260624235913627](assets/Day 3/image-20260624235913627.png)
![image-20260624235939846](assets/Day 3/image-20260624235939846.png)
![image-20260625000014903](assets/Day 3/image-20260625000014903.png)
![image-20260625000036652](assets/Day 3/image-20260625000036652.png)

#### 3.1.4 申请SSL证书

1. IIS在主页进入服务器证书功能

![image-20260625001034157](assets/Day 3/image-20260625001034157.png)

2. 创建证书申请

![image-20260625001158737](assets/Day 3/image-20260625001158737.png)
![image-20260625001419616](assets/Day 3/image-20260625001419616-17823176602361.png)
![image-20260625001528024](assets/Day 3/image-20260625001528024.png)
![image-20260625001617051](assets/Day 3/image-20260625001617051.png)

3. 证书web注册网站申请证书

![image-20260625001839573](assets/Day 3/image-20260625001839573.png)
![image-20260625001854123](assets/Day 3/image-20260625001854123.png)
![image-20260625001958230](assets/Day 3/image-20260625001958230.png)
![image-20260625002109783](assets/Day 3/image-20260625002109783.png)
![image-20260625002248743](assets/Day 3/image-20260625002248743.png)
![image-20260625002248745](assets/Day 3/image-20260625002248745.png)

4. 完成证书申请

![image-20260625002440112](assets/Day 3/image-20260625002440112.png)
![image-20260625002533088](assets/Day 3/image-20260625002533088.png)
![image-20260625002552182](assets/Day 3/image-20260625002552182.png)

#### 3.1.5 设置SSL网站

1. 添加绑定https

![image-20260625002918447](assets/Day 3/image-20260625002918447.png)

2. 要求SSL 

![image-20260625003026739](assets/Day 3/image-20260625003026739.png)
![image-20260625003116470](assets/Day 3/image-20260625003116470.png)
![image-20260625004108853](assets/Day 3/image-20260625004108853.png)

### 3.2 VPN

#### 3.2.1 网络拓扑图

```mermaid
graph TD
    DC["<b>DC</b><br/><b>主机名：</b>wx01<br/><b>LAN1 IP：</b>192.168.7.10/24</br><b>GW：</b>192.168.7.20"]
    SDC["<b>SDC</b><br/><b>主机名：</b>wx02<br/><b>LAN1 IP：</b>192.168.7.20/24<br/><b>LAN2 IP：</b>192.168.8.20/24"]
    Client["<b>Client</b><br/><b>主机名：</b>wx03<br/><b>LAN2 IP：</b>192.168.8.30/24<br/><b>VPN IP：</b>192.168.7.XX"]

    SDC --- DC
    SDC --- Client
```

#### 3.2.2 环境配置

DC：

![image-20260625214344481](assets/Day 3/image-20260625214344481.png)
![image-20260625214519256](assets/Day 3/image-20260625214519256.png)

SDC：

![image-20260625214540971](assets/Day 3/image-20260625214540971.png)
![image-20260625214640647](assets/Day 3/image-20260625214640647.png)

Client：

![image-20260625225217314](assets/Day 3/image-20260625225217314.png)
![image-20260625225504887](assets/Day 3/image-20260625225504887.png)

#### 3.2.3 重新安装SDC的远程访问

1. 删除

![image-20260625225833973](assets/Day 3/image-20260625225833973.png)
![image-20260625225902444](assets/Day 3/image-20260625225902444.png)
![image-20260625230416159](assets/Day 3/image-20260625230416159.png)

2. 安装

![image-20260625230456967](assets/Day 3/image-20260625230456967.png)
![image-20260625230523486](assets/Day 3/image-20260625230523486.png)
![image-20260625230534085](assets/Day 3/image-20260625230534085.png)
![image-20260625230608224](assets/Day 3/image-20260625230608224.png)

3. 配置并启用

![image-20260625230751120](assets/Day 3/image-20260625230751120.png)
![image-20260625230831263](assets/Day 3/image-20260625230831263.png)
![image-20260625230915273](assets/Day 3/image-20260625230915273.png)
![image-20260625230920726](assets/Day 3/image-20260625230920726.png)
![image-20260625230947425](assets/Day 3/image-20260625230947425.png)

4. 添加IPv4静态地址池

![image-20260625231447162](assets/Day 3/image-20260625231447162.png)

5. 允许L2TP/IKEv2 连接使用自定义IPsec策略

![image-20260625231605609](assets/Day 3/image-20260625231605609.png)

6. IPv4的NAT添加接口Ethernet0（192.168.7.20）和内部

![image-20260625232528731](assets/Day 3/image-20260625232528731.png)
![image-20260625232558595](assets/Day 3/image-20260625232558595.png)
![image-20260625232623353](assets/Day 3/image-20260625232623353.png)
![image-20260625232659453](assets/Day 3/image-20260625232659453.png)
![image-20260625232712221](assets/Day 3/image-20260625232712221.png)
![image-20260625232720076](assets/Day 3/image-20260625232720076.png)
![image-20260625232726403](assets/Day 3/image-20260625232726403.png)

#### 3.2.4 设置防火墙

1. 打开防火墙控制面板，高级设置

![image-20260625233507785](assets/Day 3/image-20260625233507785.png)

2. 新建入站规则

![image-20260625233625896](assets/Day 3/image-20260625233625896.png)
![image-20260625233648938](assets/Day 3/image-20260625233648938.png)
![image-20260625233702455](assets/Day 3/image-20260625233702455.png)
![image-20260625233744481](assets/Day 3/image-20260625233744481.png)

#### 3.2.5 新建用户

![image-20260625233917317](assets/Day 3/image-20260625233917317.png)
![image-20260625234014011](assets/Day 3/image-20260625234014011.png)
![image-20260625234042425](assets/Day 3/image-20260625234042425.png)
![image-20260625234059496](assets/Day 3/image-20260625234059496.png)
![image-20260625234107638](assets/Day 3/image-20260625234107638.png)
![image-20260625234138311](assets/Day 3/image-20260625234138311.png)

#### 3.2.6 Client建立vpn连接

1. 打开网络连接设置

![image-20260625234524922](assets/Day 3/image-20260625234524922.png)

2. 添加PPTP的VPN

![image-20260625234617177](assets/Day 3/image-20260625234617177.png)
![image-20260625234711648](assets/Day 3/image-20260625234711648.png)

3. 连接VPN，查看IP并测试网络连通性

![image-20260625234805566](assets/Day 3/image-20260625234805566.png)
![image-20260625234932318](assets/Day 3/image-20260625234932318.png)

4. 添加L2TP的VPN

![image-20260625235335330](assets/Day 3/image-20260625235335330.png)

5. 连接VPN，查看IP并测试网络连通性

![image-20260625235344681](assets/Day 3/image-20260625235344681.png)
![image-20260625235457763](assets/Day 3/image-20260625235457763.png)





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



