### 在Ubuntu系统下安装go的过程
1、下载go1.9.2版本 wget https://storage.googleapis.com/golang/go1.9.2.linux-amd64.tar.gz

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/start.png)

2、解压到/usr/local下面

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/tarlinux.png)

3、设置环境变量

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/bashrc.png)

在文件的最后添加两行环境变量

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/export.png)

4、source一下，使环境变量生效，执行go version看是否生效，如果没有的话，则重新export一下环境变量

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/exportagain.png)

5、将src目录放在新建的/home/cloud/lqx/go/下面

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/putsrc.png)

6、执行go build wuclient.go函数，生成可执行文件

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/gobuildfail.png)

发现GOPATH下找不到相应的第三方库，因为需要重新设置GOPATH


7、设置GOPATH    export GOPATH=/home/cloud/lqx/go

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/exportgopath.png)

8、执行后发现找不到libsodium，当前是因为安装了zeromq，但是没有安装libsodium

下面安装libsodium

export PKG_CONFIG_PATH=/usr/lib/x86_64-linux-gnu/pkgconfig

export GOPATH=/home/cloud/lqx/go/

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/getlatest.png)

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/libsodium.png)

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/tarlatest.png)

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/configure.png)

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/makeinstall.png)

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/cplibso.png)


查看安装目录

![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/dpkg.png)

显示could not的最终原因是版本的不对齐导致的，在go build的时候加上tag在不同的编译宏的条件下进行编译可以避免该问题
![](https://github.com/lvqiuxia/dfWIKIdot/blob/master/goUnderUbuntu/gobuildtag.png)