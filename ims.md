#IMS配置
IMS模块正常运行一共需要两个配置文件

1. [ims.conf.xml](#imsconfxml)， 存放在工作目录的**conf**目录下；
2. [bgcc.cfg](#bgcccfg)，存放到ims工作目录下

#目录
* [ims.conf.xml](#imsconfxml)
	* [概述](#概述)
	* [service配置](#service)
	* [param配置](#param)
	* [client配置](#client)
	* [gateway配置](#gateway)
	* [route配置](#route)
* [bgcc.cfg](#bgcccfg)

##ims.conf.xml
	IMS模块的主配置文件，xml格式，以下按照各个section进行描述

###概述
####整体格式
```
<?xml version="1.0"?>
<document type="ims/xml">
	<!-- 相关section配置项 -->
</document>
```

[回到顶部](#ims配置)

###service 
####参数含义
<table>
<tr><th>参数</th><th>含义</th><th>默认值</th></tr>
<tr><td>service.type</td><td>提供服务的类型，目前支持main类型</td><td>无</td></tr>
<tr><td>service.ip</td><td>提供服务的IP地址</td><td>无</td></tr>
<tr><td>service.port</td><td>提供服务的端口</td><td>无</td></tr>
</table>
####配置示例
```
<section type="service" description="ims basic run config">
	<service type="main" ip="127.0.0.1" port="9527"/>
</section>
```

[回到顶部](#ims配置)

###param
####参数含义
<table>
<tr><th>参数</th><th>含义</th><th>默认值</th></tr>
<tr><td>param.max-session</td><td>支持的最大会话数</td><td>2000</td></tr>
<tr><td>param.bgcc-pollsize</td><td>提供服务的线程池大小</td><td>500</td></tr>
</table>
####配置示例
```
<section type="param" description="run core param">
	<param name="max-session" value="1000"/>
	<param name="bgcc-poolsize" value="500"/>
</section>
``` 

[回到顶部](#ims配置)

###client
####参数含义
<table>
<tr><th>参数</th><th>含义</th><th>默认值</th></tr>
<tr><td>client.type</td><td>client类型，目前支持ivr、acd</td><td>无</td></tr>
<tr><td>client.allow.data</td><td>允许连接的网段，默认<font color=red>拒绝</font>提供服务</td><td>无</td></tr>
</table>
####配置示例
```
<section type="client" description="allow/deny connect to ims">
	<client type="ivr">
		<allow data="192.168.111.0/24" />
		<allow data="192.168.119.0/24" />
		<allow data="127.0.0.0/24" />
	</client>
	<client type="acd">
		<allow data="127.0.0.0/24" />
	</client>
</section>
```

[回到顶部](#ims配置)

###gateway
####参数含义
<table>
<tr><th>参数</th><th>含义</th><th>默认值</th></tr>
<tr><td>log</td><td>是否生成所有freeswitch的esl交互的日志</td><td>否</td></tr>
<tr><td>gateway.type</td><td>对接的软交换类型，目前仅支持<a href="http://www.freeswitch.org">freeswitch</a></td><td>无</td></tr>
<tr><td>gateway.id</td><td>软交换服务编号，建议不重复</td><td>无</td></tr>
<tr><td>gateway.ip</td><td>软交换服务地址</td><td>无</td></tr>
<tr><td>gateway.port</td><td>软交换服务端口，freeswitch在mod_event_sock模块配置</td><td>无</td></tr>
<tr><td>gateway.pswd</td><td>软交换服务授权密码</td><td>无</td></tr>
<tr><td>gateway.user</td><td>允许连接的网段，默认拒绝提供服务</td><td>无</td></tr>
<tr><td>gateway.max_conn</td><td>软交换支持的最大连接数</td><td>2000</td></tr>
<tr><td>gateway.dtmf</td><td>软交换使用的DTMF传递方式，如果是inband才需要配置</td><td>freeswitch配置</td></tr>
</table>
####配置示例
```
<section type="gateway" description="gateway info" log="true">
	<gateway type="freeswitch" id="0" ip="127.0.0.1" port="8022" pswd="ClueCon" 
		user="" max_conn="10" dtmf="inband"/>
</section>
```

[回到顶部](#ims配置)

###route
####说明
路由部分的配置**非常重要**，也是最复杂的一项配置，他关系到相关呼叫是否成功，整个平台是否能够正常运行。这部分的配置很大程度上影响到将来的agentbar呼叫、freeswitch的dialplan配置。

该项配置只影响坐席外呼，和**呼入无关**。

实现原理：ims在接收到外呼请求之后，会根据**主叫号码**去匹配正确的规则，来进行号码变换，主要完成以下功能：
1. 被叫来电显示的号码
2. 真正要呼叫的坐席号码
3. 真正要呼叫的被叫号码

ims平台提供了两个常量：

1. **${DN}**：表示坐席的分机号码
2. **${CALLED}**：表示外呼的原始号码

####参数含义
<table>
<tr><th>参数</th><th>含义</th><th>默认值</th></tr>
<tr><td>route.name</td><td>路由规则名称，建议不重复</td><td>无</td></tr>
<tr><td>route.condition.field</td><td>正则匹配的字段名称</td><td>无</td></tr>
<tr><td>route.condition.expression</td><td>条件正则表达式，规则使用<a href="http://www.pcre.org/">pcre</a>解析</td><td>无</td></tr>
<tr><td>route.condition.set</td><td>符合正则之后设置的相关变量</td><td>无</td></tr>
</table>
####配置示例
```
<section type="route" description="outbound route info">       
	<route name="route5" type="outbound">
        <condition field="callerno " expression="^(9999)$">
                <set disp_callerno="$1"/>
                <set call_callerno="user/$1"/>
                <set call_calledno="sofia/internal/${CALLED}@127.0.0.1:5060"/>
        </condition>
    </route>
</section>
```

[回到顶部](#ims配置)

##bgcc.cfg

bgcc通信组件的通用配置，通用配置参考[这里](bgcc)

###配置示例
```
[@log_devices]
level = TRACE
#ims主程序log
device_name = ims
filepath = ./log/ims.log
split_policy = SIZE
max_size = 500000000
layout = %D [%N] %T {%F(%L)} %C

[@log_devices]
level = TRACE
#ims事件log
device_name = imsevent
filepath = ./log/imsevent.log
split_policy = SIZE
max_size = 500000000
layout = %D [%N] %T {%F(%L)} %C

[@log_devices]
level = TRACE
#freeswitch事件log
device_name = fsevent
filepath = ./log/fsevent.log
split_policy = SIZE
max_size = 500000000
layout = %D [%N] %T {%F(%L)} %C

[@log_devices]
level = TRACE
#freeswitch的esl库生成的log
device_name = esl
filepath = ./log/esl.log
split_policy = SIZE
max_size = 500000000
layout = %D [%N] %T {%F(%L)} %C

[@log_devices]
level = TRACE
#bgcc的内部log
device_name = bgcc
filepath = ./log/ims-bgcc.log
split_policy = SIZE
max_size = 500000000
layout = %D [%N] %T {%F(%L)} %C
```

[回到顶部](#ims配置)
