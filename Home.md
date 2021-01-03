# Welcome to the IronPythonRunner wiki!

欢迎来到IronPythonRunner文档
-------------------


## 一、说明

不同于Twoone3的CpythonRunner，

IronPythonRunner采用.NET框架下的IronPython解释器

使用之前,请确保您已了解了IronPython的语法,可参考 [IronPython.org](https://ironpython.net)

为什么选择IronPython?

 - IronPython是对.NET Framework的一个极好的补充，它为Python开发人员提供了.NET Framework的强大功能。现有的.NET开发人员也可以使用IronPython作为一种快速而富有表现力的脚本语言，从零开始嵌入、测试或编写新的应用程序。

 - CLR是创建编程语言的一个很好的平台，而DLR使动态语言变得更好。此外，.NETFramework（基类库、演示基础等）为开发者提供了惊人的功能和能力。

## 二、什么是Python脚本开发

原生的AddOn的方式可以改变很多原版游戏内容，以及添加自定义的游戏内容，但一般无法实现一些较复杂的逻辑，比如右键方块时，会给予物品。这就需要使用脚本来实现了。

在Bedrock_server中，我们使用可以IronPython来编写mod脚本。

我们封装了很多的游戏事件与组件，游戏事件是指游戏内触发了某个操作或达到某一种条件（例如玩家点击方块），可以通知到我们的代码，进而实现我们的逻辑。组件是我们封装好的游戏引擎接口，可以用来设置或获取某些数据（例如操作玩家背包），或者执行一些特殊的功能。

脚本开发就是一个监听事件与调用组件的过程，配合自己的逻辑来实现很酷的玩法

## 三、搭建开发环境

1. 在VScode或者VS的新建作品→python项目，把后缀改为.net.py

2.在 [MineBBS](https://www.minebbs.com/resources/api-ironpythonrunner.1836/) 或者 [GitHub](https://github.com/Sbaoor-fly/CSR-IronPythonRunner/releases) 处下载IronPythonRunner，注意IronPythonRunner需要作为BDSNETRunner的子mod运行

3.从releases中取出SDK文件夹中的py文件放到你的插件项目同级目录

这样开发环境就搭建完成。

## 四、IronPython入门

python是一门很容易入门的编程语言，没有接触过python的开发者可以先浏览[这个网站](https://www.runoob.com/python/python-tutorial.html)的下面这些页面，跟着上面的示例代码来了解python：

 - python环境搭建
 - python基础语法
 - python函数
 - python字符串
 - python模块
 - python内置函数
    - 定义函数