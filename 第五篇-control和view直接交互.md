SweetHome3D.java中，构造函数SweetHome3D（）初始化了HomeFrameController（）

HomeFrameController继承于Controller，Controller（定义抽象方法getView（））

HomeFramePane是view层，HomeFrameController在getview中实例化了view层

在SweetHome3D.java主程序中

HomeFrameController controller = createHomeFrameController(home);

controller.displayView();

他妈的有点绕，上张图

![关系图](http://pan.baidu.com/s/1dEhKOk5)

