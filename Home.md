这家伙很懒

# 零 当初
当初是我在研究大话3的服务端,它使用了libevent,并做了lua的封装.而我想要一个可以用python做脚本的开发系统,于是自己搞了一个libevent+Python这样的一个系统,实现了CS的通信.
但是,在制作的过程中,慢慢了解到libev,并开始研究起来.很快,我有发现已经有人做了libev的Python封装,名字叫做pyev.研究之后发现这是能大大加速实现我的目标的东西,于是我放弃了自己封装c++底层的想法,进而将构架改为了纯Python.
我为实现"对程序员友好"这个目标做了很多努力,并借助Python强大的特性实现了很多快捷方便的接口,让服务端代码看起来像是一气呵成的,呵呵.
后来,我又了解到gevent这个目前来说强大到逆天的库(感谢赖勇浩),对其中的一些概念极为崇拜,并很快替换掉pyev,使之成为了网络底层.

# 一 安装&运行
### 安装easy_install
  * apt-get install python-setuptools

### 安装gevnet:
  * 安装debian编译环境  apt-get install build-essential 
  * 安装python-dev包 apt-get install python-dev   
  * 安装python-dev包 apt-get install libevent-dev
  * easy_install gevent

### 安装MessagePack
  * easy_install msgpack-python

### 安装SQLAlchemy
  * easy_install sqlalchemy

### 获取GGSvr代码
  * git clone https://github.com/coollen/GGSvr.git

### 启动服务器端
  * python init.py

### 启动子服务器
  * python init_sub.py

### 启动测试客户端
  * cd test
  * python test_client.py
  * 输入h(回车)可以显示出支持的命令 

# 二 结构说明
在init.py中将主目录下的所有的文件夹加入到了os.path中,所以没法使用任何包结构的代码(视以后需要可以修改).而分目录其实只是文件分类,并且所有文件名不能重复.
### glib
  放置GGSvr框架的所有底层库,全部功能封装成最普通的模块,提供给上层逻辑最简单的API函数.比如网络模块gnet,提供最核心的send函数.
### module
  放置游戏逻辑模块,使用者可以任意修改其中的内容.
### protocol
  放置网络协议的定义文件.
### test
  测试程序,目前有个测试客户端.
  
# 三 示例代码:最简单的oche服务器
详见test/oche.py: https://github.com/coollen/GGSvr/blob/master/test/oche.py