# 1. Portal门户入口
下图是PromAnsible的门户入口

![](https://s18.postimg.org/f7trk7zp5/portal.png)

# 2. 自动化监控
监控显示是基于grafana实现的，下面是grafana的登录窗口。缺省账户和密码都是admin.

![](https://s18.postimg.org/6csx9rns9/grafana-login.png)

## 2.1 设置监控数据来源
我们的数据是来源于prometheus服务的，因此，设置数据来源如下图所示：
![](https://s18.postimg.org/lliuntceh/grafana-add-datasource.png)
![](https://s18.postimg.org/mnt16dand/grafana-add-datasource-2.png)

## 2.2 添加被监控服务器和设备
![](https://s18.postimg.org/not9vcmg9/mgr-login.png)
### 2.2.1 添加服务器
![](https://s18.postimg.org/bmxw1cieh/mgr-server.png)

![](https://s18.postimg.org/cp82k28zd/mgr-server-add-edit.png)
### 2.2.2 添加网络设备

## 2.3 导入Dashboard文件

## 2.4 监控实例
### 2.4.1 监控Linux服务器
### 2.4.2 监控Windows服务器
### 2.4.3 监控网络设备

# 3. 自动化管理
### 系统参数配置
### 网络设备管理
### 服务器管理
### 监控参数管理
### 报警参数管理
### 自动化管理设置
### 计划任务管理
### 报警自动处理