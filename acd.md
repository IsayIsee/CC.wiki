#ACD配置
ACD模块正常运行一共需要两个配置文件

1. [acd.conf](#acdconf)， 存放在工作目录的**conf**目录下；
2. [bgcc.conf](#bgccconf)，存放在工作目录的**conf**目录下；

#目录

* [创建数据库](#创建数据库)
	* [安装数据库](#安装数据库)
	* [建库和建表](#建库和建表)
	* [初始化数据](#初始化数据)
* [acd.conf](#acdconf)
	* [mysql配置](#mysql)
	* [log配置](#log)
	* [eventlog配置](#eventlog)
	* [calllog配置](#calllog)
	* [acd配置](#acd)
	* [acd_backup配置](#acd_backup)
	* [ims配置](#ims)
	* [agent配置](#agent)
* [bgcc.conf](#bgccconf)

##创建数据库
	acd启动需要依赖于mysql数据库，因此启动acd之前需要建立相关的表结构和完成数据初始化。

###安装数据库
参考[mysql官方wiki](http://dev.mysql.com/doc/refman/5.0/en/installing.html)

###建库和建表
1. 获取脚本[platform/acd/schema.sql](https://github.com/Baidu-ecom/CC/blob/master/platform/acd/sql/schema.sql)
2. 执行脚本```$ mysql -u root -p  < schema.sql```

###初始化数据
1. 获取脚本[platform/acd/data.sql](https://github.com/Baidu-ecom/CC/blob/master/platform/acd/sql/data.sql)
2. 执行脚本```$ mysql -u root -p  < data.sql```

##acd.conf
	ACD模块的主配置文件，ini文件格式，以下按照各个section进行描述

###mysql
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>dbhost</strong></td>
<td>数据库IP地址</td>
<td>无</td>
</tr>
<tr>
<td><strong>dbport</strong></td>
<td>数据库端口</td>
<td>无</td>
</tr>
<tr>
<td><strong>dbusername</strong></td>
<td>数据库用户名</td>
<td>无</td>
</tr>
<tr>
<td><strong>dbpasswd</strong></td>
<td>数据库密码</td>
<td>无</td>
</tr>
<tr>
<td><strong>dbname</strong></td>
<td>数据库名称</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[mysql]
dbhost : 127.0.0.1
dbport : 9033
dbusername : root
dbpasswd : 123456
dbname : acddb
```

[回到顶部](#acd配置)

###log
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>log_count</strong></td>
<td>单个日志文件达到该行数，归档该日志文件</td>
<td>无</td>
</tr>
<tr>
<td><strong>log_filecount</strong></td>
<td>当前日志文件个数超过该数目，删除最早日志文件</td>
<td>无</td>
</tr>
<tr>
<td><strong>log_level</strong></td>
<td>日志等级, 0: crit， 1：warn， 2：notice， 3:debug</td>
<td>无</td>
</tr>
</tbody>
</table>

####配置示例
```
[log]
log_count : 50000
log_filecount : 10
log_level : 3
```

[回到顶部](#acd配置)

###eventlog
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>eventlog_count</strong></td>
<td>单个日志文件达到该行数，归档该日志文件</td>
<td>无</td>
</tr>
<tr>
<td><strong>eventlog_filecount</strong></td>
<td>当前日志文件个数超过该数目，删除最早日志文件</td>
<td>无</td>
</tr>
<tr>
<td><strong>eventlog_level</strong></td>
<td>日志等级, 0: crit， 1：warn， 2：notice， 3:debug</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[eventlog]
eventlog_count : 50000
eventlog_filecount : 10
eventlog_level : 3
```

[回到顶部](#acd配置)

###calllog
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>calllog_count</strong></td>
<td>单个日志文件达到该行数，归档该日志文件</td>
<td>无</td>
</tr>
<tr>
<td><strong>calllog_filecount</strong></td>
<td>当前日志文件个数超过该数目，删除最早日志文件</td>
<td>无</td>
</tr>
<tr>
<td><strong>calllog_level</strong></td>
<td>日志等级 , 0: crit， 1：warn， 2：notice， 3:debug</td>
<td>无</td>
</tr>
<tr>
<td><strong>calllog_timeout</strong></td>
<td>日志切割时间间隔 , 单位：秒</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[calllog]
calllog_count : 50000
calllog_filecount : 10
calllog_level : 3
calllog_timeout : 60
```

[回到顶部](#acd配置)

###acd
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>sendevent_threadcount</strong></td>
<td>并发给agent推送事件的线程数</td>
<td>无</td>
</tr>
<tr>
<td><strong>agent_timeout</strong></td>
<td>坐席超过该时间没有心跳，则签出该坐席, 单位：秒</td>
<td>无</td>
</tr>
<tr>
<td><strong>default_anishow</strong></td>
<td>默认为主叫显示的主叫号码</td>
<td>无</td>
</tr>
<tr>
<td><strong>default_destshow</strong></td>
<td>默认为被叫显示的主叫号码</td>
<td>无</td>
</tr>
<tr>
<td><strong>password</strong></td>
<td>命令项密码</td>
<td>无</td>
</tr>
<tr>
<td><strong>request_timespan</strong></td>
<td>每隔该时间，解锁锁定超时坐席 , 单位：秒</td>
<td>无</td>
</tr>
<tr>
<td><strong>queue_timespan</strong></td>
<td>当前队列没有路由请求，线程堵塞时间 , 单位：秒</td>
<td>无</td>
</tr>
<tr>
<td><strong>skill_count</strong></td>
<td>默认最大技能数目，系统运行过程中，当前技能数超过该数目，会动态扩展</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[acd]
sendevent_threadcount : 10
agent_timeout : 60
default_anishow : 110
default_destshow : 119
password : 654321
request_timespan : 30
queue_timespan : 1
skill_count : 10
```

[回到顶部](#acd配置)

###acd_backup
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>other_host</strong></td>
<td>另一台acd地址</td>
<td>无</td>
</tr>
<tr>
<td><strong>other_port</strong></td>
<td>另一台acd心跳端口</td>
<td>无</td>
</tr>
<tr>
<td><strong>this_port</strong></td>
<td>本机acd心跳端口</td>
<td>无</td>
</tr>
<tr>
<td><strong>acdheartbeat_timesmax</strong></td>
<td>另一台acd超过该时间没有心跳，则本机自动置为主机, 单位：秒</td>
<td>无</td>
</tr>
<tr>
<td><strong>acdheartbeat_timespan</strong></td>
<td>acd间心跳间隔 , 单位：秒</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[acd_backup]
other_host : 10.36.159.19
other_port : 9999
this_port : 9977
acdheartbeat_timesmax : 3
acdheartbeat_timespan : 3
```

[回到顶部](#acd配置)

###ims
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>main_server_ip</strong></td>
<td>ims主机地址</td>
<td>无</td>
</tr>
<tr>
<td><strong>main_server_port</strong></td>
<td>ims主机端口</td>
<td>无</td>
</tr>
<tr>
<td><strong>back_server_ip</strong></td>
<td>ims备机地址</td>
<td>无</td>
</tr>
<tr>
<td><strong>back_server_port</strong></td>
<td>ims备机端口</td>
<td>无</td>
</tr>
<tr>
<td><strong>imsheartbeat_timesmax</strong></td>
<td>acd到ims心跳失败次数超过该值，acd尝试连接另一台ims</td>
<td>无</td>
</tr>
<tr>
<td><strong>imsheartbeat_timespan</strong></td>
<td>acd到ims心跳间隔 , 单位：秒</td>
<td>无</td>
</tr>
<tr>
<td><strong>ims_proxy_num</strong></td>
<td>acd到ims连接数</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[ims]
main_server_ip : 10.23.240.177
main_server_port : 9123
back_server_ip : 10.36.159.56
back_server_port : 9527
imsheartbeat_timesmax : 3
imsheartbeat_timespan : 3
ims_proxy_num : 10
```

[回到顶部](#acd配置)

###agent
####参数含义
<table>
<thead>
<tr>
<th>参数</th>
<th>含义</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>port</strong></td>
<td>acd响应坐席请求端口</td>
<td>无</td>
</tr>
<tr>
<td><strong>thread_num</strong></td>
<td>acd响应坐席请求线程数</td>
<td>无</td>
</tr>
</tbody>
</table>


####配置示例
```
[agent]
port : 8123
thread_num : 10
```

[回到顶部](#acd配置)

##bgcc.conf
bgcc通信组件的通用配置，通用配置参考[这里](bgcc)

####配置示例
```
[@log_devices]
level = WARN
device_name = bgcc
filepath = ./log/bgcc.log
split_policy = SIZE
max_size = 500000000
layout = %D [%N] %T {%F(%L)} %C
```

[回到顶部](#acd配置)