eclient 适用于win上校园网用inode客户端拨号的客户端 
目前支持开机自启，自动连接

前端由易语言编写

核心程序由c/c++编写，移植于linux下的njit-client，有能力者希望可以继续更新下去

编译： 
编译需要的东西和运行需要的东西 下有需要的易语言的自绘支持库和用到的模块，还有编译client需要的pcap的头文件等 
ConsoleApplication3就是client的源码，在vs2015下新建 
eclient由易语言编译 
notify.dll是易语言与c之间通信的中转站，但是会造成定时自动退出，所以最后一个版本client被编译成命令行程序

运行：
需要安装winpcap和vc2015运行库，编译需要的东西和运行需要的东西 下有

eclient beta5最终版下载
https://raw.githubusercontent.com/1377195627/eclient/master/eClientBeta5%E6%9C%80%E7%BB%88%E7%89%88.zip
