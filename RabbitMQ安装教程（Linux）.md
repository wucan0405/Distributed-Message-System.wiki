## 下载erlang源代码及RabbitMQ rpm安装包
* wget http://www.erlang.org/download/otp_src_R16B02.tar.gz
* wget http://www.rabbitmq.com/releases/rabbitmq-server/v3.2.0/rabbitmq-server-3.2.0-1.noarch.rpm
## 编译安装erlang
* 解压otp_src_R16B02.tar.gz
* tar -zxvf  otp_src_R16B02.tar.gz
* 利用yum安装erlang编译环境
* yum -y install make ncurses-devel gcc gcc-c++ unixODBC unixODBC-devel openssl openssl-devel
* 配置erlang
* cd opt_src_R16B02
* ./configure --prefix=/usr/local/erlang --enable-smp-support --enable-threads --enable-sctp --enable-kernel-poll --enable-hipe --with-ssl
* 编译安装erlang
* make && make install
## 设置环境变量
* vi /etc/profile   
1. ERL_HOME=/usr/local/erlang
1. PATH=$ERL_HOME/bin:$PATH
1. export ERL_HOME PATH
* 让环境变量立即生效
* source /etc/profile
## 安装RabbitMQ
* rpm -i --nodeps rabbitmq-server-3.2.0-1.noarch.rpm --nodeps
## 启动rabbitmq
* rabbitmq-server start