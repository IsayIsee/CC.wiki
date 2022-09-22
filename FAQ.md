####acd server启动之后coredump

> **原因**：Makefile中的版本号设置引起的。打开Makefile，这句代码 "VERSION = ${shell echo $$SCMPF_MODULE_VERSION}"中，"{shell echo $$SCMPF_MODULE_VERSION}"是代码在特定编译机上获取的版本号，如在本机上编译，该变量为空，则会导致该问题。
  
> **解决办法**：是改为 VERSION = “1-1-2-14”，“1-1-2-14”为当前开源代码的版本号，然后重新编译，启动即可。

####与系统并发性相关的几个重要参数设置
> **1**. IMS相关配置文件ims.conf.xml中，max_conn建议设置为50；

> **2**. IVR的配置文件conf/system.conf中，maxsendhandle建议设置为50；配置文件conf/inbound.conf中，maxinboundchannum建议    设置为120；

> **3**. Freeswitch的配置文件autoload_configs/switch.conf.xml中，max_session建议设置为10000，sessions-per-second建议设置为300。