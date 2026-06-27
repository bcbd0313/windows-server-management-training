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
