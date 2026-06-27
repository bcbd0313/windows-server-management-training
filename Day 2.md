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
