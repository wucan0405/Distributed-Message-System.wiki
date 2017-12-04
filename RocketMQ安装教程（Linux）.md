## 下载安装包
* alibaba-rocketmq.tar.gz
## 解压
* tar -zxvf alibaba-rocketmq.tar.gz
## 设置执行权限
* chmod +x  ./alibaba-rocketmq/bin/*
## 调整内存（一般测试环境内存较小，建议修改内存配置）
* 修改xml文件
* cd bin
* vi mqadmin.xml  
* vi mqbroker.xml  
* vi mqnamesrv.xml  
* vi mqfiltersrv.xml
* 删除如下两行
1. <-XX:PermSize>128M<-XX:PermSize>
1. <-XX:MaxPermSize>128M<-XX:MaxPermSize>
* 修改启动文件
* vi runserver.sh  
* vi runbroker.sh
* 修改为如下两行
1. JAVA_OPT="${JAVA_OPT} -server -Xms512m -Xmx512m -Xmn256m"
1. JAVA_OPT="${JAVA_OPT} -XX:+UseConcMarkSweepGC -XX:CMSInitiatingOccupancyFraction=70 -XX:+CMSParallelRemarkEnabled -XX:SoftRefLRUPolicyMSPerMB=0 -XX:+CMSClassUnloadingEnabled -XX:SurvivorRatio=8 -XX:+DisableExplicitGC"
### 开启nameserver
* nohup ./mqnamesrv >/dev/null 2>&1 &
### 开启mqbroker
* 设置nameserver地址
* export NAMESRV_ADDR=localhost:9876
* nohup ./mqbroker >/dev/null 2>&1 &
## 测试是否安装成功
* bash tools.sh com.alibaba.rocketmq.example.quickstart.Producer
* bash tools.sh com.alibaba.rocketmq.example.quickstart.Consumer
### 关闭服务
* ./mqshutdown namesrv
* ./mqshutdown broker