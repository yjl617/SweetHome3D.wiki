SweetHome3D.java中，构造函数SweetHome3D（）初始化了HomeFrameController（）

HomeFrameController继承于Controller，Controller（定义抽象方法getView（））

HomeFramePane是view层，HomeFrameController在getview中实例化了view层

在SweetHome3D.java主程序中

HomeFrameController controller = createHomeFrameController(home);

controller.displayView();

他妈的有点绕，上张图

![关系图](http://nj02all01.baidupcs.com/file/d66176cd7ecede833b9a2593a3e2d3a1?bkt=p3-1400d66176cd7ecede833b9a2593a3e2d3a196c20659000000003d40&fid=4196856402-250528-928120078420141&time=1452585072&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-zhOY17o%2FMHjp0938YZZFYQ6migI%3D&to=nj2hb&fm=Nan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Nanjing02,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400d66176cd7ecede833b9a2593a3e2d3a196c20659000000003d40&sl=73203790&expires=8h&rt=pr&r=391463342&mlogid=270441411382829123&vuk=4196856402&vbdid=1476434418&fin=%E6%97%A0%E6%A0%87%E9%A2%98.png&fn=%E6%97%A0%E6%A0%87%E9%A2%98.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=270441411382829123&dp-callid=0.1.1)

