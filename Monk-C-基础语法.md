####1. 使用代码片段
	
    Monk-C 里面有一些定式写法，内容格式固定
    可以使用代码编辑工具的代码片段功能来自动生成，无需手写
	
    如何在Xcode中使用代码片段
    https://developer.apple.com/library/ios/recipes/xcode_help- source_editor/chapters/CreatingaCustomCodeSnippet.html
	
    一个方便在SublimeText中使用代码片段的插件
    https://packagecontrol.io/packages/SnippetMaker
	
####2. Symbol表 & 避免重复包含

    C语言编译器按出现顺序存入标识符（Symbol）到表中（Symbol Table）
    先出现的先入表，后续代码无法引用一个不在表中的标识符
    所以在C语言中，如果B函数调用A函数，那么一定要按顺序定义：

    void A_func() {
	…
    }
	
    void C_func(); //前向声明

    void B_func(){
        A_func();
        C_func();
    }

    void C_func(){ //声明的实现
	…
    }

    在一些不方便按顺序定义的情况下，可以使用前向声明的方法来让标识符
    先“占位”先入表，具体实现可以在后续代码中给出。
    C语言的这个特性非常重要，MC语言同样遵循这个规律。

    由于C语言的 #include 指令仅仅进行内容拷贝工作，往往造成头文件被
    重复包含，头文件中的标识符定义重复，编译出错
    通常上C语言开发者会通过在所有.h文件中使用一个宏来避免这个问题

    #ifndef __MyClass__
    #def __MyClass__
	
    //your code here
	
    #endif

    如果 __MyClass__ 有了定义就跳过整个文件，这个宏可以确保每个头文件
    只被包含一次，__MyClass__ 可以是任意形式的写法，不过必须确保唯一

    很多IDE会有C语言文件的模版自动包含上述宏，您完全没必要手写
    即使没有您也可以通过自定义代码片段的方法让工具自动为您写出

####3. monkc.h & 预编译头文件.pch

	MC本身并没有改动C编译器，仅仅是一个静态链接库 libmonkc.a
	为了使用定义好的各种语法糖，需要  #include "monkc.h"
	然而在所有MC类的.h文件中包含monkc.h显然是一件麻烦事情
	
	好在C语言编译器有一项方便的功能叫：预编译头文件（pre-compiled headers）
	该文件一般以.pch后缀结尾，编译器会自动把里面所有的定义存到全局符号表中
	方便在软件的任何模块直接引用
	
	在 Xcode 建立的工程中，有一个预编译头文件.pch
	您可以把 #include "monkc.h" 写到.pch文件里避免在每一个文件中引用它
	
	对于在命令行里使用 clang 编译的工程，也可以通过 
	clang -ccl -include-pch your.pch 来指定编译器前端(ccl)来包含pch文件
	然后把 #include "monkc.h" 写到.pch文件里

####4. 声明类（写在.h文件中）

	//没有成员变量的类
	class(MyClass, MCObject);
	
	//含有成员变量的类
	class(MyClass, MCObject,
	     char *name;
	     float scale;
	     int   age);
	
	类是由class()语法糖声明的，分号结尾
	其中类名和父类名都是必填项，逗号结尾（没有后续内容时逗号省略）
	所有MC类都必须有父类，无可继承的时候，需要设定MCObject为父类
	
	成员变量选填，分号结尾（没有后续内容时分号省略）
	所有成员变量只能声明，无法赋值
	
####5. 声明方法（写在.h文件中，类声明下边）

	//没有参数和返回值的方法
	method(MyClass, void, noArgsMethod, voida);
	
	//返回rtype类型值的带有2个参数的方法
	method(MyClass, rtype, methodName, int arg1, int arg2);
	
	方法是由method()语法糖声明的，分号结尾
	头部 method(MyClass,  指定了方法所在的类名
	后续代码跟传统C语言方法声明同样顺序，只不过都用逗号分隔
	跟C语言一样返回值必填，无返回值时使用 void
	区别于C的是MC要求在无参数列表的时候需要使用 voida 占位
	代表void arguments
	
	方法的参数类型有一些限制，后续介绍
	用户可以简单的认为，方法参数列表跟C函数的一样即可
	
####6. 实现类（写在.c文件中）
	
	//写在开头的定式
	oninit(MyClass) 
	{
		If(init(Super)) {
			//在这里进行成员变量的初始化
			return obj;
		}else{
			return mull;
		}
	}
	
	//写在结尾的定式
	onload(MyClass)
	{
		If(load(Super)){
			//在这里进行方法的绑定
			return cla;
		}else{
			return mull;
		}
	}
	
	这对定式，界定了一个类实现的－开始和结束
	oninit()/onload() 这对语法糖定义了一对会被运行时调用的回调函数
	
	当新建一个实例时，运行时会去查找全局(类对象)表，如果该类第一次被实例化
	运行时会先调用对应的 onload 回调函数，绑定这个类的所有方法
	并将其(类对象)加载到全局表中。下次直接从表中取出。
	
	init()/load() 这对语法糖手工的调用了父类的 oninit()/onload() 回调函数
	跟其他语言在初始化的时候调用 super.init() 一样，目的是为了继承父类
	的变量初始值和方法
	
	其中返回的 obj / cla 分别代表 object 和 class_instance
	是暗藏在 oninit()/onload() 回调函数中的指针，后面我会详细介绍
	符号 mull 等价于 NULL 特殊定义和改为小写只是为了做区别
	
	oninit()/ onload()/init()/load() 这四个语法糖都直接传入方法名字，不需要引号
	这两个定式不需要手写，在很多IDE和编辑器里，都支持代码片段功能(Code Snippet)

####7. 实现方法（写在.c文件中）

	//返回int类型值的带有2个参数的方法
	method(MyClass, MCBool, isAgeInRange, int min, int max)
	{
		If(obj->age  => min && var(age) <= max) {
			return MCTrue;
		}
		return MCFalse; 
	}
	
	方法的实现需要写在 oninit() / onload() 之间
	实现方法用到的语法糖 method() 跟声明它时完全相同，可以直接复制.h中的声明
	并粘贴到.c文件中，把分号换为｛｝就可以按传统C函数的写法编写方法内容
	
	obj->age，每个方法暗藏一个 MyClass* obj 指针，用来访问成员变量 
	var(age)， 语法糖用来访问一个类的成员变量，其本身等价于 obj->age
	
####8. 绑定方法（写在 onload 回调函数中）

	binding(MyClass, MCBool, isAgeInRange, int min, int max);
	
	绑定方法的语法糖格式跟声明方法格式完全一样，只有关键字变化 method->binding
	所以绑定方法的时候，也完全不需要重写一遍，只要到.h文件中复制方法声明
	然后粘贴到.c文件的onload回调函数中，然后替换掉method为binding
	
	像这样的便于“复制－粘贴”的语法是Monk-C的一大特色，这种对称的语法
	在方便了代码编写的同时，也提高了代码的可读性。我称它们为“语法对”
	
	我们刚刚学了第一个语法对 method -> binding
	其命名方式也采取“名词－动词”格式，都是自然完整的英语单词不用缩写
	您无需特殊记忆关键字，会写英语单词就自然会写Monk-C代码
	
####9. 新建和清理对象

	MyClass* instance = new(MyClass);
	
	使用 new() 语法糖可以新建一个对象，只有类名称一个参数
	然后在不需要这个实例的地方调用 release(instance ); 释放内存
	跟 Objective-C 一样，Monk-C使用引用计数方法来管理内存（Reference Counting）
	
	计数逻辑如下：
		○ new(Class)  新建一个对象的时候计数为 1
		○ retain(object) 将计数加 1
		○ release(object) 将计数减 1
	
	当计数为0时，对象从内存中释放。引用计数具有很好的性能同时使用方便
	不过如果您希望有垃圾回收器自动替您管理内存的话，一些开源GC可以选择
	比如GDW－GC： https://github.com/ivmai/bdwgc
	只需要替换掉Monk-C运行时中的 malloc() 函数为 GC_MALLOC()
	并注释掉 release() 删除所有的 free() release() 调用

	//清理函数bye的代码定式
	method(MyClass, void, bye, voida)
	{
		//清理代码
		release(obj->mem1);
		release(obj->mem2);
		//父类清理代码
		Super_bye(0, sobj, 0);
	}
	
	当一个类在其对象被释放前，需要做些清理工作的时候
	您可以声明并绑定一个名为bye的方法，该方法会在对象被释放前
	被MC运行时自动调用，强烈推荐把这段定式保存为代码片段
	免得手工敲入时忘记调用父类清理代码而造成内存泄漏

####10. 方法调用

	//静态调用
	MyClass_isAgeInRange(0, instance, 20, 30);
	
	//动态调用
	ff(instance, isAgeInRange, 20, 30);
	
	对于一个对象，Monk-C 有静态和动态2种方法调用
	静态的方法调用就是C语言本身的函数调用，类名_方法名(地址, 对象, 参数列表);
	只不过需要额外传入2个参数：（0，instance －－－地址，对象）
	其中地址永远为0，只有动态调用时才会由运行时传入一个地址值
	
	动态方法调用是采用消息传递的概念，ff(对象，消息，参数列表)
	
####11. 响应消息和严格模式
	
	所有静态调用都会跟传统C语言一样有编译器做类型检查，更安全
	但动态方法调用就不一样了：对象可能会响应消息，也可能不响应
	参数也不会被编译器检查
	
	严格模式：
	默认情况下当对象无法响应消息时MC运行时会打印一个警告log
	并退出整个进程 exit(-1) 
	
	如此设定的目的在于，开发阶段尽早发现无法被响应的消息
	不过对于运行中的软件，您肯定不希望软件经常 crash
	这个时候需要修改 monkc.h 中的一个宏定义为 #define MC_STRICT_MODE 0
	来关闭严格模式，这样就不会退出整个进程
	
####12. 方法调用最佳实践
	
	Monk-C 鼓励使用者分清使用静态和动态调用的场合，在开发效率和运行效率间找到平衡
	
	静态调用：
	在一些被频繁调用的场合，比如3D引擎的绘制函数中，每一点微小的延迟都会影响帧率
	FPS，在对象类型已知的情况下，多使用静态方法调用可以大大提高效率
	
	动态调用：
	在对象类型不固定，想要实现多态（Polymorphism）的时候
	动态调用只关注对象能不能以及如何响应消息，对象类型不重要
	这就是面向对象领域著名的鸭子类型（duck typing）概念：
	“当看到一只鸟走起来像鸭子，游泳起来像鸭子，叫起来也像鸭子，
	那么这只鸟就可以被称为鸭子”
	
	总之静态调用有编译器帮你做类型检查，更安全，同时由于所有方法地址在编译时已经
	确定，静态调用的执行效率是最高的。
	而动态调用虽然不安全，但在设计大的软件架构的时候，经常需要对一组类型并不相同的
	对象进行统一操作。这个时候传递消息要灵活的多。传统的静态语言如C++通常是靠接口，
	范型，虚函数等等概念来实现，没有动态语言传递消息这么简单直接。
