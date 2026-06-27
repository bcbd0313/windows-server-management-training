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
  
     



