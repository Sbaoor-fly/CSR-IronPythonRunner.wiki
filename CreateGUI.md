 - mc.CreateGUI

| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 重建一个GUI对象 | 创建的GUI对象 | 无附带参数 |

[例] gui = mc.creatGUI("test")

 - gui.AddLabel(msg)

| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 为GUI对象添加一条文本 | 无 | msg : 描述文本|

[例] gui.AddLabel("123")

 - gui.AddInput(msg,msg)

| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 为GUI对象添加一个输入框 | 无 | msg : 描述文本 |

[例] gui.AddInput('随便来的什么？','写在这里哦')

 - gui.AddSlider(msg,int0,intmax)


| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 为GUI对象添加一个游标滑块 | 无 | msg : 描述文本，int0 : 滑块初始位置，intmax : 最大格数 |

[例] gui.AddSlider('这是游标滑块哦',1,10)

 - gui.AddToggle(msg)

| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 为GUI对象添加一个开关 | 无 | msg : 描述文本 |

[例] gui.AddToggle('这是一个开关')

 - gui.AddStepSlider(msg,int0,list)

| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 为GUI对象添加一个矩阵滑块 | 无 | msg : 描述文本，int0 : 滑块初始位置，list ： list类型的选项 |

[例] gui.AddStepSlider('这是一个矩阵滑块',0,'[1,2,3]')

 - gui.AddDropdown(msg,int0,list)

| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 为GUI对象添加一个下拉框 | 无 | msg : 描述文本，int0 : 滑块初始位置，list ： list类型的选项 |


[例] gui.AddDropdown('如你所见，下拉框',0,'[1,2,3]')

 - gui.SendToPlayer(uuid)


| 描述 | 返回值 | 参数详解 |
| :-----| :----: | ----: |
| 发送GUI给玩家 | 表单ID | uuid ： 玩家对应uuid|

[例] gui.SendToPlayer(d['uuid'])
