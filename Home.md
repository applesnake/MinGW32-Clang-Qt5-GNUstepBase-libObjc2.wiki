Welcome to the MinGW32-Clang-Qt5-GNUstepBase-libObjc2 wiki!

这个项目不是一个程序，这个项目用于记录基于MinGW32（Windows）的libobjc2编译生成、Windows版本的GNUStepBase同MinGW32版本的Qt混合使用的过程和注意事项。

为什么是MinGW32？MinGW W64的稳定性不是太好，弄出来的程序经常莫名其妙的就飞了，MinGW32稳定性更高。
另外GNUstep for Windows也是32位版本的。大多数GUI程序都不是内存怪物，需要超过4G内存的怪物程序真的很少，即使有也多数是服务程序。

1. 安装GNUstep for Windows。
2. 安装最新的MinGW32 并覆盖掉先前安装产生的GNUstep附带的MinGW以及MSYS。
3. 下载预编译的Windows 32位clang包并覆盖到GNUstep的安装目录下，此次采用了3.7.1。
4. 从Github上获取libobjc2的MinGW修正版本。
5. 执行make -f MinGW.make，然后会看到链接失败。
6. 链接失败的原因有几个：
（1）multiple definition 多重定义。用clang的"--allow-multiple-definition"选项忽略之。
（2）没有链接libgcc。链接命令中有-lgcc_s但是没有-lgcc，加上。这不是脚本的问题而是clang调用ld时传递的参数中就没有。
（3）没有链接libpsapi。加上-lpsapi，还是clang调用ld的参数问题。
复制链接命令，执行上述修改后直接执行即可在build目录下生成最终的a和dll文件。因为只需要生成一次，所以并不需要特别的去修改MinGW.make文件。这样libobjc2就搞定了。
7. 安装MinGW32版本的Qt5。
8. 增加的新的构建套件，并参考项目文件创建mingw-clang的qmake spec文件。在项目创建后修改构建套件并添加spec参数为mingw-spec（名字随便啦）。
9. 参考附带的pro文件中的设置添加GNUstepBase的头、库路径以及链接库指令。
10. 完成啦，♪(^∇^*)。

PS：为什么要在Qt中用GNUstepBase（Foundation那堆东西）？
首先，C++缺乏运行时自省能力，虽然Qt用moc做了大量工作不过还是没有运行时自省能力。

其次：看重Cocoa/GNUstep的通知机制，这个机制可以大幅简化有些蹩脚的程序、程序间消息传递开发。（虽然还没测试过是否真的好用……）

再次：ObjC结合libdispatch可以进一步简化多线程开发，虽然libdispatch在windows下并不算特别完善，但总还是一种选择。受不了pthread的时候可以弄来用用。

PS2：clang的编译选项用的-ObjC++，QT都是C++的，ObjC和Qt没法直接混合。ObjC和C++之间只要遵循接口调用，在语言上做到井水不犯河水即可相安无事。不要妄图用C++类去继承ObjC的类，也不要妄图做给C++添加delegate这种事儿，官方早就说了——不行！

PS3：在异常方面C++的C++的管，ObjC的ObjC管，仍然要井水不犯河水——ObjC一般情况下并不了解C++的异常，其实也不需要……毕竟是两个体系。
