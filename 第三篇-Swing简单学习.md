Swing Mvc架构，ui风格可插拔，这点挺好的，发现一个挺好用好看的ui插件

BeautyEye

http://www.oschina.net/p/beautyeye?fromerr=pa9GRC5P

第一步：引入beautyeye_lnf.jar

核心分发jar包 beautyeye_lnf.jar 位于“/dist/”目录。


第二步：在代码中使用BeautyEye

加入以下代码，即可将你的Java程序界面更换成BeautyEye的外观：

public static void main(String[] args)
{
    try
    {
        org.jb2011.lnf.beautyeye.BeautyEyeLNFHelper.launchBeautyEyeLNF();
    } catch(Exception e)
    {
    //TODO exception
    }
    ..................... 你的程序代码 .........................
    ..................... 你的程序代码 .........................
}

就这样，打开页面，风格就变了，真爽

SWING UI 元素:
下列是当使用 SWING 来设计 GUI 时常用的控件列表。

Sr. No.	控件 & 描述
1	JLabel
JLabel 对象是一个在容器中放置文本的组件。
2	JButton
该类创建一个有标签的的按钮。
3	JColorChooser
JColorChooser 提供一个控制面板，设计允许用户操作和选择颜色。
4	JCheck Box
JCheckBox 是一个图形化的组件，它的状态要么是 on（true）要么是 off（false）。
5	JRadioButton
JRadioButton 类是一个图形化的组件，在一个组中，它的状态要么是 on（true）要么是off（false）。
6	JList
JList 组件呈现给用户一个滚动的文本项列表。
7	JComboBox
JComboBox 组件呈现给用户一个显示菜单的选择。
8	JTextField
JTextField 对象是一个文本组件，它允许编辑单行文本。
9	JPasswordField
JPasswordField 对象是一个专门用于密码输入的文本组件。
10	JTextArea
JTextArea 对象是一个文本组件，它允许编辑多行文本。
11	ImageIcon
ImageIcon 控件是一个图标界面的实现，它从图像描绘图标
12	JScrollbar
Scrollbar 控件代表一个滚动条组件，为了让用户从值的范围中选择。
13	JOptionPane
JOptionPane 提供了一组提示用户输入值的标准对话框，或者通知他们其他东西。
14	JFileChooser
JFileChooser 控件代表一个对话框窗口，用户可以从该对话框窗口选择一个文件。
15	JProgressBar
随着任务完成的进展，进度条显示任务完成的百分比。
16	JSlider
JSlider 让用户在有界区间内通过滑动旋钮图形化地选择一个值。
17	JSpinner
JSpinner 是一个单行输入字段，它让用户从一个有序序列中选择一个数字或者一个对象值。


**Swing界面布局常用的：

border布局，流式布局，网格布局**

Swing事件处理机制：

监听器 - 它也被称为作为事件处理。监听器负责产生对一个事件的响应。

从 Java 实现的角度来看，监听器也是一个对象。监听器等待直到它接收到一个事件。

一旦收到该事件，监听器进程的事件就返回。

