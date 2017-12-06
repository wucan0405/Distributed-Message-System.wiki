## 下载安装包
* http://download.zeromq.org/
## 解压、编译、安装
* tar -xvf zeromq-4.1.4.tar.gz
* cd zeromq-4.1.4
*  ./configure --prefix=/opt/toolschain/zeroMQ/zeromq_gcc/ --without-libsodium
* make && make install
## 将libzeromq.so的路径加入ld.so.conf中（root权限）
* vi /etc/ld.so.conf
* /opt/toolschain/zeroMQ/zeromq_gcc/lib
### 保存后执行如下命令
* ldconfig
