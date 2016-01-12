SweetHome3D.java中，构造函数SweetHome3D（）初始化了HomeFrameController（）

HomeFrameController继承于Controller，Controller（定义抽象方法getView（））

HomeFramePane是view层，HomeFrameController在getview中实例化了view层

在SweetHome3D.java主程序中

HomeFrameController controller = createHomeFrameController(home);

controller.displayView();

他妈的有点绕，上张图

![关系图](http://nj02all01.baidupcs.com/file/059180a8c9d995025cbc8c503ede391b?bkt=p3-1400059180a8c9d995025cbc8c503ede391b8d062c45000000005dc4&fid=4196856402-250528-421756475455656&time=1452585638&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-z%2FkPLy%2BhdP8zPys%2Btl0pR9RqYNw%3D&to=nj2hb&fm=Nan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Nanjing02,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400059180a8c9d995025cbc8c503ede391b8d062c45000000005dc4&sl=73138254&expires=8h&rt=pr&r=111521750&mlogid=270593239845301138&vuk=4196856402&vbdid=1476434418&fin=%E6%97%A0%E6%A0%87%E9%A2%98%281%29.png&fn=%E6%97%A0%E6%A0%87%E9%A2%98%281%29.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=270593239845301138&dp-callid=0.1.1)

