# kcptun交叉编译mipsle：

`1.根据golang官方文档说明：（1.8版本支持mipsle相关）`

`2.之前不太了解golang，参考xtaci给出的链接进行编译，问题比较多；（此路直接放弃）`

`3.docker是比较好的一条路线；（不仅熟悉docker，也可使用现成的编译环境，不过对于我来讲还是想动手试试）`

参考链接： https://blog.csdn.net/zjqlovell/article/details/81507859

`4.基于go1.10版本编译：（注：https://github.com/gomini/go-mips32.git 已经很久不维护了，别再去下载了）`

### 步骤：
### 1).编译安装golang1.4，golang1.4版本以上都需要先安装1.4版本进行编译高版本源码；
参考：https://github.com/northbright/Notes/blob/master/Golang/china/install-go1.6-from-source-on-centos7-in-china.md
### 2).编译安装golang1.10版本:

ubuntu15.10:

https://github.com/golang/crypto.git

https://github.com/golang/net.git

可提前下载放在$GOPATH目录下(golang.org/x),防止下载超时

windows10: （可忽略）

可以直接使用已经编译好的版本go1.8 （https://pan.baidu.com/s/1A2wIMQW69glMIoF4m26x8Q）

### 3).kcptun源码编译：

`// 下载kcptun` 

`go get -v  github.com/xtaci/kcptun/client` 

`go get -v  github.com/xtaci/kcptun/server`

`// 编译` 

**I）自动编译**

cd github.com/xtaci/kcptun;  

./build_release.sh 

a16990724b19d9cc3d704786ada0e01ccc8d4c62  kcptun-linux-amd64-20180809.tar.gz 

cb12e9fe5ab4fccfc1e87af2b0bc8cccddfc2f74  kcptun-linux-386-20180809.tar.gz 

c3e6800b670f14ed70fe59203bd05fe5b35e3338  kcptun-darwin-amd64-20180809.tar.gz 

66d6d7b96eaaf5242561b7831ae2b440ea73be1c  kcptun-darwin-386-20180809.tar.gz 

4fd27a2dc248d083dff9785267a9b502aa2af4fc  kcptun-windows-amd64-20180809.tar.gz 

3254214a7a619f64700f3c0b66bc9ea24b42cd83  kcptun-windows-386-20180809.tar.gz 

6af777ad61a691da7e8c1af2d2a7e77e3ddafd91  kcptun-freebsd-amd64-20180809.tar.gz 

7160ad30d1fe0b933d52d9e9889017c5da21c2a9  kcptun-freebsd-386-20180809.tar.gz 

4e71eb008f679c039270321653b3d1d7f75d746a  kcptun-linux-arm-20180809.tar.gz 

005b189edd80fbab8443fc60ba7666422e691f69  kcptun-linux-mipsle-20180809.tar.gz 

61e66d8b176b293925db5de1c6de0dd4615dc5a1  kcptun-linux-mips-20180809.tar.gz 

**II) 手动编译：**

VERSION=`date -u +%Y%m%d` 

LDFLAGS="-X main.VERSION=$VERSION -s -w" 

env CGO_ENABLED=0 GOOS=linux **GOARCH=mipsle** GOMIPS=softfloat go build -ldflags "$LDFLAGS" -o client_linux_mips  github.com/xtaci/kcptun/client 

env CGO_ENABLED=0 GOOS=linux **GOARCH=mipsle** GOMIPS=softfloat go build -ldflags "$LDFLAGS" -o server_linux_mips  github.com/xtaci/kcptun/server 
