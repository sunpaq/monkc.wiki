####1. 父类方法静态调用

    //动态调用父类方法（跟调用子类方法做法一样，只需知道父类消息名）
`    ff(obj, methodName, 20, 30);`

    //静态调用父类方法
    Super_methodName(0, &(obj->super), 20, 30);
    Super_methodName(0, sobj, 20, 30);

    由于静态方法调用有编译器进行类型检查，静态方法的第二个参数
    MyClass* obj，必须传入正确类型的对象，否则编译器报错

    在基础语法章节，我们知道每个类方法实现中，暗藏一个 指针MyClass* obj
    用来访问对象数据。而每个对象内部含有一个父对象结构体 obj->super
    利用C语言取地址运算符&，我们可以得到父对象指针 &(obj->super)

    在静态调用其父类方法时，需要传入父对象指针 &(obj->super) 
    sobj 是一个语法糖等价于 &(obj->super)，用来简化代码

####2. 工具方法

    实际软件开发过程中，我们有时仅仅需要一个跟类相关联的简单C函数
    函数中无需访问任何对象数据，所有数据都从参数传入
    这些函数全局使用，无需使用前new一下，
    不准备动态调用它，所以也无需绑定

    //声明一个工具方法（.h）
    utility(MyClass, int, onePlusAnother, int arg1, int arg2);
    //实现一个工具方法（.c）
    utility(MyClass, int, onePlusAnother, int arg1, int arg2)
    {
        return arg1 + arg2;
    }
    //调用工具方法
    MyClass_onePlusAnother(10, 20);

    工具方法的语法糖仅仅是简单的把类名和方法名用下划线连接起来
    没有地址传入，没有隐藏的obj指针。仅仅是单纯的C函数

    那为什么不直接写C函数？
    因为 utility() 语法糖的格式跟普通方法 method() 的格式完全一致
    当您想把一个工具方法变成普通类方法时，
    只需把关键字 utility 换成 method，并在onload回调函数中绑定它
    您就可以通过obj指针访问对象数据了，反过来的转换同样方便

    在一个工具方法被设计出来时，我们往往很难断定它今后会不会用到对象数据
    这时utility 到method 的无缝切换特点就鼓励您放心大胆的按自己的设计去写

####3. 内部函数

    内部函数的叫法完全是为了区别于传统C函数，并强调其“不对外公开”
    下文中所有出现“函数”的地方一律等价于“内部函数”

    //一个名为 fly 的内部函数
    function(int, fly, voida)
    {
        varscope(Duck);
        printf("I am %s, flying", var(name) );
    }

    内部函数是只写在.c文件中，不对外公开的特殊方法（无法在.h头文件中声明）
    内部函数跟方法几乎完全一样，其语法糖为 function 并不带类名

    方法声明
    method(Class, int, fly, voida)	
    函数声明
    function(int, fly, voida)

    方法绑定
    binding(Class, int, fly, voida)
    函数绑定
    mixing(int, fly, voida)

    方法静态调用
    Class_fly(0, obj, 0)
    函数静态调用
    fly(0, obj, 0)

    方法和函数的动态调用完全一致：
    ff(obj, fly, 0);

    在绑定内部函数的时候使用语法糖 mixing，含义是在公开方法里混入内部函数
    在没有文档的情况下，外部不知道具体消息名，达到隐藏内部接口的目的

    如果不对内部函数进行绑定，在外部是无法访问的
    这时内部函数就变成了完全私有的函数了

####4. obj指针定型

    跟方法一样，每个内部函数都暗藏一个 obj 指针，用于访问对象数据
    由于函数语法糖省略了类名，传入的指针是 MCObject＊类型的，名为 _obj
    所以在访问对象数据时，需要对指针类型进行一次强制转换
    才能通过 obj->value 或 var(value) 这样的写法来访问数据

    MyClass* obj = (MyClass*)_obj;
    为了简化代码，MC定义了一个语法糖：varscope(MyClass);
    写在函数实现第一行，独占一行，完全等价于上述强制转换代码。

####5. 协议

    熟悉Objective-C的人一定知道一个概念：协议
    在其它语言中，这个概念一般被叫做：接口 ／抽象方法
    这个概念在MC里面就是说一个类如果遵守某个协议
    那么它一定可以响应协议里规定的消息（动态调用）
    外部程序可以放心的向它发送协议消息

    MC使用内部函数和C语言的 #include 宏命令，来实现协议功能：

    --------DuckProtocol.h-------- //协议文件
    mixing(void, fly, int height);
    mixing(void, swim, voida);
    mixing(void, guagua, voida);

    --------Abird.c---------------------//类文件
    function(void, fly, int height)
    {
        printf("I fly %d meters high", height);
    }

    function(void, swim, voida)
    {
        printf("I am swiming");
    }

    function(void, guagua, voida)
    {
        printf("Gua~ Gua~ !");
    }

    onload(Abird)
    {
        if(load(Bird)) {
            #include "DuckProtocol.h"//自动拷贝协议内容
            return cla;
        }else{
            return mull;
        }
    }

    如上所示，协议功能只是一种巧妙的代码写法，并没有引入新语法。
    协议文件绑定所有需要响应的消息，#include 宏可以自动拷贝所有内容
    如果遵守该协议的类没有实现对应的内部函数，绑定过程自然会编译出错

    所以我们可以断言，一个遵守某协议的类，可以响应这个协议规定的所有方法
    为了在.h头文件中清楚的标示出一个类所遵守的协议
    MC设计了 including() 语法糖，在头文件中起注释作用
    例如：

    including(DuckProtocol.h);
    class(Abird, Bird,
	  int age;
	  int power;
	  char* name);

    当这个类的用户查看头文件的时候，就会明确的知道
    可以向其发送所有 DuckProtocol.h 包含的消息

####6. 计算量 & 计算函数

    在软件开发实践中，我们常常需要某个对象的某个数据可以实时更新
    每次访问它的时候，都返回一个经由一套固定算法得出的计算值
    这样做可以根据已有数据计算出新数据，大大减少固定数据的个数

    如下例子中，地面坦克垂直上方的侦察机有三个固定数据：
    V1     坦克车高
    V2     车顶到飞机距离
    radius 飞机到目标距离

    有两个计算量：
    distance 坦克到目标的地面距离
    height   飞机到地面的高度

    //.h文件
    class(SpyPlane, AirForceWeapon,
          int v1;
          int v2;
          computing(double, distance);//声明计算量
          computing(double, height);//声明计算量
          double radius);

    //.c文件
    compute(double, distance);//在绑定前声明计算函数
    compute(double, height)//在绑定前实现计算函数
    {
        varscope(SpyPlane);
        return var(v1) + var(v2);
    }
    oninit(SpyPlane)
    {
        if(init(SpyPlane)) {
	    var(v1) = 2;
	    var(v2) = 3;
	    var(height) = height;//绑定计算量－计算函数
	    var(distance) = distance;//绑定计算量－计算函数
	    var(radius) = 5;
	    return obj;
        }else{
	    return mull;
        }
    }
    compute(double, distance)//具体实现
    {
        varscope(SpyPlane);
        //sinx^2 + cosx^2 = 1 毕达哥拉斯恒等式
        double cosr = cvar(height) / var(radius);//内部引用计算量cvar()
        double sinr = sqrt(1 / cosr^2);
        return var(radius) * sinr;
    }
    //坦克从外部访问侦察机的计算量
    SpyPlane* sp = new(SpyPlane);
    sp->distance(sp);
    sp->height(sp);

    上述代码声明了两个计算量，实现了两个计算函数，
    并在对象初始化时绑定了它们。注意如下区别：

    计算量	                
    computing(type, vname)
    计算函数
    compute(type, fname)

    内部引用计算量	        
    obj->vname(obj)	        
    cvar(vname)
    外部访问计算量
    obj->vname(obj)

    绑定计算量和计算函数的操作必须在对象初始化时（oninit）完成
    var(vname) = fname;
    计算函数 fname 必须在绑定前声明或实现，否则无定义
    计算函数 fname 和计算量 vname 可以同名

    对于侦察机而言：
    坦克车高度固定，侦察机与车顶距离靠无线电测量
    到目标距离靠激光测量，v1, v2, radius 三个量都是已知且飞机关心的量

    对于坦克而言：
    需要侦察机提供实时飞行高度，保证在无线通信范围内
    需要侦察机提供自己到目标的距离，方便调整火力精确打击

    故事结局：
    侦查机类使用计算量和计算函数，出色的完成了地面坦克交给的任务
    实时测量并更新数据，在打击恐怖分子的作战中荣立一等功 ：）