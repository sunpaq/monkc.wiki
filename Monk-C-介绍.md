#### 1. GitHub 链接

    [https://github.com/sunpaq/monkc](https://github.com/sunpaq/monkc)
    BSD协议下开源
	
#### 2. 语言特点

    Monk-C 是用来辅助C语言编程的一个库，简称MC，没有官方中文名。
    MC没有改动C语言编译器，所以不是一种编程语言。不过由于其宏命令增加了一些语法，
    本文档全当它是一门新语言来讲解。

    Monk-C语言的名字含义是：“僧侣使用的C语言”。起名原因当然不是因为作者出家。
    而是希望使用者能有一颗僧侣修行般的心，摒弃花样繁多的高级技术和框架API，
    通过提高底层开发水平来学习并享受编程的乐趣，参透计算机科学的本质。

    MC语言受苹果Objective-C启发，也是动态语言。
    MC语言使用C99标准C，支持多平台。目前专注在支持 以下平台：
    X86_64［MacOS ／Linux］
    ARM64 ［iOS ／Android］

#### 3. 名词解释

    - MCRuntime: MC 的运行时库，动态的绑定和调用方法，是在面向对象方面对C语言的扩展。
	
    - Lemontea:（柠檬茶）MC 的基础库，封装了POSIX标准操作系统的很多API，
	        如字符串操作，文件操作，多线程等。目前很不完善不推荐使用。
	
    - mcbuild: MC 语言的命令行编译工具，取代传统的make工具，使用户无需编写Makefile
	       就可以编译C/C++/MC工程。工具本身由Ruby编写，可以单独使用不依赖MC
	       工具在rubygem上可以下载 (gem install mcbuild)。

    - mcpp: MC 预处理器(preprocessor)，是用来优化加速MC语言的，是个可选工具。
	    在编译前计算消息的哈希值，可以加速动态方法的调用速度。
	    会被集成到 mcbuild 脚本中换用Ruby编写，目前很不完善不推荐使用。
	
    - 语法糖：使用C语言宏编写，用来简化面向对象C代码

#### 4. 常用语法糖

    class
    computing
	
    compute
    method
    function
    utility
	 
    oninit
    onload
    init
    load
    binding
    mixing
	
    var
	
    new
    ff

    总计16个，学会这16个关键字的使用，您就可以使用Monk-C自由的编写软件了！
    （所有这些语法糖都定义在 monkc.h 文件中，当这些关键字跟您的现有系统有命名冲突时
    您可以直接修改他们的名字）