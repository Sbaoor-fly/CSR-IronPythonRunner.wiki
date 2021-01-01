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

## 二、API定义接口 

### 通用数据处理

(1) ```tool.WriteAllText(path,text)```

 - 覆盖式写入文件

(2) ```tool.AppendAllText(path,text)```

 - 向文件中追加写入

(3) ```tool.ReadAllLine(path)```

 - 返回一个list，每个value为文件的每一行

(4) ```tool.ShareData(key,value)```

 - 设置一个共享数据,共享成功返回0，不成功返回1

(5) ```tool.GetShareData(key)```

 - 获得一个共享数据,若无key则返回1

(6) ```tool.ChangeShareData```

 - 修改共享数据,修改成功返回0，不成功返回1

(7) ```tool.RemoveShareData(key)```

 - 移除共享数据,移除成功返回0，不成功返回1

(8) ```tool.WriteInfo(PluginName,msg)```

 - 以INFO格式向控制台输出

(9) ```tool.WriteWarn(PluginName,msg)```

 - 以WARN格式向控制台输出

(10) ```tool.WorkingPath()```

 - 返回BDS完整工作路径

(11) ```tool.HttpPost(Url,DataStr)```

 - 发起一个非异步HttpPost请求

(12) ```tool.HttpGet(Url,DataStr)```

 - 发起一个非异步HttpGet请求

(13) ```tool.CreateDir(path)```

 - 创建文件夹

(14) ```tool.IfFile(path)```

 - 返回一个bool值判断文件是否存在

(15) ```tool.IfDir(path)```

 - 返回一个bool值判断文件夹是否存在

### MC玩家互动相关功能

(1) ```mc.runcmd(cmd)```
							
 - 执行后台命令

(2) ```mc.MCCSAPIVERSION()```

 - 返回CSR版本

(3) ```mc.logout(msg)```
	  									
 - 向控制台输出

(4) ```mc.getOnLinePlayers()```
								
 - 获取在线玩家

(5) ```mc.getPlayerAbilities(uuid)```
							
 - 获取uuid对应玩家能力表

(6) ```mc.getPlayerAttributes(uuid)```
						
 - 获取uuid对应玩家属性表

(7) ```mc.getPlayerEffects(uuid)```
							
 - 获取uuid对应玩家所有效果表

(8) ```mc.getscoreboard(uuid,scoreboardname)```
				
 - 获取对应uuid玩家特定计分板的数值

(9) ```mc.addPlayerItem(uuid,id,aux ,count)```	
			
 - 为uuid对应玩家添加特定物品id和特定特殊值的物品count个

(10) ```mc.setCommandDescribe(key,descripition)```
			
 - 设置一个描述为description的key指令

(11) ```mc.teleport(uuid,x,y,z,did)```		
					
 - 传送uuid对应玩家到did维度的x,y,z处

(12) ```mc. setPlayerBossBart(uuid,title,percent)```		

 - 设置uuid对应玩家标题为title，血条百分比为percent的boss血条

(13) ```mc.setPlayerSidebar(uuid,title,list)```	

 - 设置uuid对应玩家侧边栏，标题为title，内容为json格式的list

(14) ```mc.getPlayerItems(uuid)```		
					
 - 获取uuid对应玩家物品

(15) ```mc.setPlayerPermissionAndGametype(uuid, modes)```
		
 - 设置uuid对应玩家新游戏与权限模式

(16) ```mc.disconnectClient(uuid,tips)```		
					
 - 强制断开uuid对应玩家连接

(17) ```mc.transferserver(uuid, addr, port)```
				
 - 传送uuid对应玩家到IP为addr的服务器port端口

(18) ```mc.getPlayerMaxAttributes(uuid)```	
					
 - 获取uuid对应玩家最大能力表

(19) ```mc.tellraw(player,msg)```

 - 向对应玩家发送msg信息

(20) ```mc.talkAs(uuid,msg)```

 - 模拟uuid对应玩家说一句话

(21) ```mc.getPlayerMaxAttributes(uuid)```

 - 获取uuid对应玩家最大能力表

(22) ```mc.sendSimpleForm(uuid,title,contest,buttons)```

 - 向uuid对应玩家发送一个简单的表单，返回表单id

(23) ```mc.releaseForm(formid)```

 - 放弃一个id为formid的表单

(24) ```mc.removePlayerBossBar(uuid)```

 - 清除uuid对应玩家boss血条

(25) ```mc.removePlayerSidebar(uuid)```

 - 清除uuid对应玩家侧边栏

(26) ```mc.sendCustomForm(uuid,json)```

 - 向uuid对应玩家发送一个自定义表单，返回表单id

```json
'{"content":[{"type":"label","text":"这是一个文本标签"},{"placeholder":"水印文本","default":"","type":"input","text":""},{"default":true,"type":"toggle","text":"开关~或许是吧"},{"min":0.0,"max":10.0,"step":2.0,"default":3.0,"type":"slider","text":"游标滑块！？"},{"default":1,"steps":["Step 1","Step 2","Step 3"],"type":"step_slider","text":"矩阵滑块？!"},{"default":1,"options":["Option 1","Option 2","Option 3"],"type":"dropdown","text":"如你所见，下拉框"}], "type":"custom_form","title":"这是一个自定义窗体"}'
```

(27) ```mc.sendModalForm(uuid, title, contest, button1,button2)```

 - 向uuid对应玩家发送一个模式对话框，返回表单id

(28) ```mc.setServerMotd(motd ,isshow)```

 - 设置服务器MOTD，isshow为一个bool值

(29) ```mc.reName(uuid, name)```

 - 重命名一个玩家

(30) ```mc.runcmdAs(uuid, command)```

 - 模拟玩家执行一个命令

(31) ```mc.selectPlayer(uuid)```

 - 查询uuid对应玩家基本信息

(32) ```mc.creatPlayerObject(uuid)```

 - 创建玩家指针对象

(33)```mc.creatGUI()```

 - 创建GUI对象

### 社区对接API

(1) ```pfapi.AddMoney(playername,value)```

 - 增加玩家计分板金钱

(2) ```pfapi.RemoveMoney(playername,value)```

 - 扣除玩家计分板金钱

(3) ```pfapi.GetMoney(playername)```

 - 获取玩家计分板金钱

(4) ```pfapi.GetUUID(playername)```

 - 获取玩家UUID

(5) ```pfapi.HasOpPermission(playername)```

 - 返回一个bool值判断玩家是否有op权限

(6) ```pfapi.FeedbackTellraw(playername,msg)```

 - 返回tellraw消息发送玩家Actionbar信息

(7) ```pfapi.SendActionbar(playername,msg)```

 - 发送玩家Actionbar信息

(8) ```pfapi.AddCommandDescribe(key,describe)```

 - 添加指令描述

(9) ```pfapi.DelCommandDescribe(key)```

 - 删除指令描述

(10) ```pfapi.ExecuteCmd(cmd)```

 - 运行服务器命令(自动拦截刷屏)

(11) ```pfapi.ExecuteCmdAs(playername,cmd)```

 - 运行玩家命令(自动拦截刷屏)

### MC核心玩法相关功能

| 监听器 | 是否可拦截 | 描述 |
| :-----| :----: | ----: |
|mobdie|否|生物死亡|
|respawn|否|	玩家重生|
|inputcommand|是|玩家输入指令|
|equippedarm|否|玩家穿戴盔甲|
|destroyblock|是|玩家破坏方块|
|inputtext|是|玩家输入文本|
|attack|是|玩家攻击|
|server_command|是|服务器后台输入指令|
|load_name|否|加载玩家名字|
|player_left	|否|玩家退出|
|formselect	|否|玩家选择表单|
|useitem|是|玩家使用物品|
|placeblock	|是|玩家放置方块|
|levelexplode|是|方块/实体爆炸|
|pistonpush|是|活塞推动方块|
|blockcmd|是|命令方块执行命令|
|npccmd|是|NPC执行命令|
|openchest|是|开启箱子|
|closechest|否|关闭箱子|

(1) *load_name*

    xuid —— 玩家对应xuid

    uuid ——玩家对应uuid

    playername —— 玩家名称

    ipport —— 玩家IP与端口


(2) *player_left*

    xuid —— 玩家对应xuid

    uuid ——玩家对应uuid

    playername —— 玩家名称

    ipport —— 玩家IP与端口

(3) *server_command*

    cmd —— 后台输入的指令

(4) *attack*

    actorname —— 被攻击实体名称

    playername ——攻击者名称

    dimensionid —— 玩家所在维度ID

    XYZ —— 玩家所处位置

(5) *inputtext*

    msg —— 输入的文本

    dimensionid —— 玩家所在维度ID

    XYZ —— 玩家所在位置

(6) *destroyblock*

    blockid —— 方块id

    XYZ —— 玩家所在位置

    position —— 方块所在位置

    blockname —— 方块名称

(7) *mobdie*

    scrname —— 伤害源名称

    mobname —— 实体名称

    dimensionid —— 生物所在维度ID

    playername —— 若为玩家死亡则附带此项

(8) *respawn*

    XYZ —— 玩家所在位置

    dimensionid —— 玩家所在维度ID

    playername —— 玩家名称

(9) *inputcommand*

    cmd —— 玩家输入的指令

    dimensionid —— 玩家所在维度ID

    playername —— 玩家名称

    XYZ —— 玩家所在位置

(10) *equippedarm*

    itemid —— 物品id

    itemcount —— 物品数量

    itemname —— 物品名字

    itemaux —— 物品特殊值

    solt —— 操作格子

    XYZ —— 玩家所在位置

(11) *formselect*

    formid —— 表单id

    selected —— 选择项

    uuid —— 玩家uuid

    playername —— 玩家名称

(12) *useitem*

    itemid —— 物品id

    itemcount —— 物品数量

    itemname —— 物品名字

    itemaux —— 物品特殊值

    playername —— 玩家名称

    XYZ —— 玩家所在位置

    position —— 方块所在位置

(13) *placeblock*

    XYZ —— 玩家所在位置

    position —— 方块所在位置

    blockid —— 方块id

    blockname —— 方块名字

    dimensionid —— 方块所在维度ID

(14) *levelexplode*

    blockid —— 爆炸方块id

    entityid —— 爆炸实体id

    blockname —— 爆炸方块名称

    entityname—— 爆炸实体名称

    position —— 爆炸所在位置

    explodepower —— 爆炸强度

    dimensionid —— 爆炸所在维度ID

(15) *npccmd*

    npcname —— npc名称

    actionid —— 选择项

    actions —— 指令列表
    
    position —— npc所在位置

    entityid —— ncp实体id

    entityname —— npc实体名称

    dimensionid —— npc所在维度ID

(16) *pistonpush*

    targetposition —— 被推动的方块所在位置

    targetblockid —— 被推动的方块id

    targetblockname ——被推动的方块名称
     
    dimensionid —— 活塞所在维度ID

    blockid —— 活塞id

    blockname —— 活塞名称
(17) *blockcmd*

    cmd —— 执行的命令

    position —— 命令方块所在位置

    dimensionid —— 命令方块所在维度ID

    type —— 执行者类型

    tickdelay —— 执行间隔

(18) *openchest*

    XYZ —— 玩家所在位置

    position —— 箱子所在位置

    blockid —— 箱子id

    blockname —— 箱子名字

    dimensionid —— 箱子所在维度ID

(19) *colsechest*

    XYZ —— 玩家所在位置

    position —— 箱子所在位置

    blockid —— 箱子id

    blockname —— 箱子名字

    dimensionid —— 箱子所在维度ID

## 三、示例

这里提供一个重生锚防炸的示例

```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
def load_plugin():
    print('[AntiAnchor] 重生锚防爆加载成功！')
def levelexplode(a): #注册爆炸监听
    d = eval(a) #把传入的字符串数据转换为字典
    if d['blockid'] == '-272' and d['dimensionid'] == '0':
        mc.WriteWarn('AntiAnchor','已拦截位于主世界'+str(d['postion'])+'的重生锚爆炸')
        return False #return False代表拦截，如果不拦截什么都不需要做
```

或许我们可以利用IronPython的特性玩点好玩的

```Python
#! /usr/bin/env python
# -*- coding:utf-8 -*-
from System import *  #没错，这是NET标准库
def load_plugin():
    System.Console.WriteLine("示例插件加载成功！")
```

输出

    >> 示例插件加载成功！

怎么样，是不是很神奇（狗头）

## 四、用BDS调试插件

IPYR加载插件的时候会以 *load_plugin()* 函数作为主入口

如果插件里面没有这个函数，IPYR不会加载这个插件

编写ipy插件对开发者的py编程水平要求很高

但是这又怎么能难到我们呢？

IPYR运行时可以用ipy reload来重载插件，

不过需要注意热重载会清空共享数据，而且py插件内的变量会被清空。