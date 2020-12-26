Welcome to the CSR-IronPythonRunner wiki!
=================

一、说明

不同于Twoone3的CpythonRunner，

IronPythonRunner采用.NET框架下的IronPython解释器

使用之前,请确保您已了解了IronPython的语法,可参考 [IronPython.org](https://ironpython.org)

二、编写帮助文档  
### ——MCPYAPI——

mc.runcmd(cmd)
							
 - 执行后台命令

mc.MCCSAPIVERSION()

 - 返回CSR版本

mc.logout(msg)
	  									
 - 向控制台输出

mc.getOnLinePlayers()
								
 - 获取在线玩家

mc.getPlayerAbilities(uuid)
							
 - 获取uuid对应玩家能力表

mc.getPlayerAttributes(uuid)	
						
 - 获取uuid对应玩家属性表

mc.getPlayerEffects(uuid)	
							
 - 获取uuid对应玩家所有效果表
mc.getscoreboard(uuid,scoreboardname)	
				
 - 获取对应uuid玩家特定计分板的数值

mc.addPlayerItem(uuid,id,aux ,count)		
			
 - 为uuid对应玩家添加特定物品id和特定特殊值的物品count个

mc.setCommandDescribe(key,descripition)		
			
 - 设置一个描述为description的key指令

mc.teleport(uuid,x,y,z,did)			
					
 - 传送uuid对应玩家到did维度的x,y,z处

mc. setPlayerBossBart(uuid,title,percent)			

 - 设置uuid对应玩家标题为title，血条百分比为percent的boss血条

mc.setPlayerSidebar(uuid,title,list)		
		

 - 设置uuid对应玩家侧边栏，标题为title，内容为json格式的list
mc.getPlayerItems(uuid)				
					
 - 获取uuid对应玩家物品

mc.setPlayerPermissionAndGametype(uuid, modes)	
		
 - 设置uuid对应玩家新游戏与权限模式

mc.disconnectClient(uuid,tips)		
					
 - 强制断开uuid对应玩家连接

mc.transferserver(uuid, addr, port)	
				
 - 传送uuid对应玩家到IP为addr的服务器port端口

mc.getPlayerMaxAttributes(uuid)		
					
 - 获取uuid对应玩家最大能力表

mc.tellraw(player,msg)

 - 向对应玩家发送msg信息

mc.talkAs(uuid,msg)

 - 模拟uuid对应玩家说一句话

mc.getPlayerMaxAttributes(uuid)	

 - 获取uuid对应玩家最大能力表

mc.sendSimpleForm(uuid,title,contest,buttons)

 - 向uuid对应玩家发送一个简单的表单，返回表单id

mc.releaseForm(formid)

 - 放弃一个id为formid的表单

mc.removePlayerBossBar(uuid)

 - 清除uuid对应玩家boss血条

mc.removePlayerSidebar(uuid)

 - 清除uuid对应玩家侧边栏

mc.sendCustomForm(uuid,json)

 - 向uuid对应玩家发送一个自定义表单，返回表单id

mc.sendModalForm(uuid, title, contest, button1,button2)

 - 向uuid对应玩家发送一个模式对话框，返回表单id

