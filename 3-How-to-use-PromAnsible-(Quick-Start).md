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
### 3.1 监控参数设置

![](https://s5.postimg.cc/pqnatpkdj/monitor-parameters.png) 

上图是监控参数设置四个内容

| 监控参数        | 监控说明           | 
| ------------- |:-------------:| 
| 监控服务设置    | 这是prometheus的监控服务参数设置，可以监控服务器和支持SNMP协议的网络设备，一般是自动生成 |
| 报警服务设置    | 这是PromAnsible和AlertManager直接的webhook接口配置，一般情况下不需要修改  |
| 报警规则设置    | 这是prometheus的缺省报警规则配置，一般情况下不需要修改  |
| SNMP监控设置    | 这是prometheus的缺省的SNMP配置，一般情况下不需要修改       |

### 3.2 报警参数管理
| 功能名称        | 功能说明           | 
| -------------  |:-------------:| 
| 上传按钮        | 管理员可以上传微信企业号的关注二维码，方便他人关注这个企业微信号收到的报警消息|
| 编辑按钮        | 管理员配置PromAnsible和微信企业号之间的互联互通所需要的各项参数 |

![](https://s5.postimg.cc/6bcj0rjfb/monitor-wechat.png)

页面上还提供了一个测试按钮，如果配置正确的话，关注企业微信号后，你的手机微信将会收到如下图所示的报警消息

![](https://s5.postimg.cc/5zv2nm5fr/monitor-wechat-test.png)

### 3.3 自动化管理设置

- 初始页面

![]( https://s5.postimg.cc/78njn7k9j/zdhsz-1.png)
- 设置Git代码仓库

![](https://s5.postimg.cc/k8zajt6vr/zdhglsz-set-git.png)
- 提取最新的Git代码（先点击“显示日志”按钮再提取git代码）

![](https://s5.postimg.cc/z4xtrfd5j/git-clone-log.png)
- 更新后的页面

![](https://s5.postimg.cc/90gii4yhj/zdhsz-2.png)

### 3.4 计划任务管理
点击“定期运行”按钮，如下图所示。

![](https://s5.postimg.cc/kbj667047/schedule-1.png)

并根据wizard的提示完成配置后，就能够在计划任务管理页面中看到新生成的计划任务

### 3.5 报警自动处理
在页面上选择一个报警项目，然后点击“添加处理任务”，

![](https://s5.postimg.cc/ebvf2r53r/alarm-server-down.png)

最终的页面显示为

![](https://s5.postimg.cc/oyp8870ef/alarm-renwu.png)

这意味着，当server down的报警消息发出后，配置好的ansible任务将会自动被调用执行。
