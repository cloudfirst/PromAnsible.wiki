# 1. Portal门户入口
成功安装后，PromAnsible的门户入口如下图所示

![](https://s5.postimg.cc/v5mdjv5yf/portal.png)

# 2. 自动化监控
自动化监控是基于grafana实现的，缺省账户和密码都是admin.

## 2.1 设置监控数据来源
我们的数据是来源于prometheus服务的，因此，如下图所示来设置数据来源：

![](https://s5.postimg.cc/6p47pgxiv/grafana-add-datasource-2.png)

## 2.2 添加被监控服务器和设备
现在从portal中登录进入“自动化运维”，缺省账户和密码都是admin.

登录成功后的管理界面如下图所示：

![](https://s5.postimg.cc/wkny8qjxz/mgr.png)

其中，注意服务器类型中的参数(注意大小写)
- NODE 代表Linux服务器，其监听端口为9100
- WIN_NODE 代表Windows服务器，其监听端口为9182
管理员可以根据需要添加其它服务器类型和监听端口，例如数据库服务器，WEB服务器等。

### 2.2.1 添加服务器
这是服务器的管理界面

![](https://s5.postimg.cc/j3qzpx72f/mgr-server.png)

这是添加新的服务器的输入窗口

![](https://s5.postimg.cc/ll2qx6yon/mgr-server-add-edit.png)

### 2.2.2 添加网络设备

这是网络设备的管理界面，可以在此添加和管理网络设备。

![](https://s5.postimg.cc/i2qr097x3/netdevice-mgr.png)

### 2.2.3 生成监控配置文件

在网络设备管理界面和服务器管理界面上的右上角，都有一个“生成监控文件”的按钮，如下图所示

![](https://s5.postimg.cc/96fywvubr/gen-monitor-config.png)

点击后，后台服务会根据配置好的服务器和网络设备信息，自动生成最新的监控配置文件，并自动跳转到监控配置文件的浏览/编辑页面。如下图所示：

![](https://s5.postimg.cc/cekg9dj07/edit-monitor-config.png)

## 2.3 导入Dashboard文件
现在可以导入grafana的dashboard文件，把前面配置的监控功能以图形化的方式展现出来。

dashboard文件是json格式的文件，定义了读取哪些监控指标数据，以及以何种方式显示。我们在[PromAnsible/webconfig/grafana/dashboard/](https://github.com/cloudfirst/PromAnsible/tree/master/webconfig/grafana/dashboard)目录下提供了四份现成的dashboard文件供使用。其中
- prometheus-system_rev4.json 服务器性能指标监控dashboard文件
- prometheus-system_rev4-cn.json 服务器性能指标监控dashboard文件中文版
- snmp-interface-throughput_rev4.json 网络设备性能指标监控dashboard文件
- snmp-interface-throughput_rev4-cn.json 网络设备性能指标监控dashboard文件中文版

## 2.4 监控实例
- 监控Linux服务器

![](https://s5.postimg.cc/pbc10ylo7/monitor-linux.png)
- 监控Windows服务器

![](https://s5.postimg.cc/bvp0b2ah3/monitor-windows.png)
- 监控网络设备

![](https://s5.postimg.cc/hwmp86mtj/monitor-network.png)

# 3. 自动化管理
### 系统参数配置
### 网络设备管理
### 服务器管理
### 监控参数管理
### 报警参数管理
### 自动化管理设置
### 计划任务管理
### 报警自动处理