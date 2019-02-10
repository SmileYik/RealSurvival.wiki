  
**有问题, 你提出来, 我有时间有心情的话, 会写这里的. 脑残问题除外**  

# 在开始前要做的事情  
你可能需要了解下《提問的智慧》：[原文](http://www.catb.org/~esr/faqs/smart-questions.html) | [译文](https://github.com/ryanhanwu/How-To-Ask-Questions-The-Smart-Way/blob/master/README-zh_CN.md)  
你可能还需要了解下服务器中文件夹的含义，如下所示：  
  
    |<-(服务器根目录)
      |logs <- （存放服务器日志的文件夹）
        |latest.log <- （服务器最后运行的日志文件）
      |plugins <-（存放服务器插件的文件夹）
        |RealSurvival <- （存放RealSurvival的配置文件的文件夹）
        |RealSurvival.jar <- （RealSurvival插件本体）
  
## 下面是不愉快的回答时间  
### Q: 为什么我将插件放入plugins文件夹没效果呢？  
A：请注意使用java8或以上版本，如果有用过较为古老的插件版本，请尝试删除古老版本的配置文件。  
若这些都达到了，请将服务器启动时的log提交给我。  
  
### Q： 为什么我没有得病,但是一直都有Debuff呢?
A: 在默认的config.yml中的"illness-effects"下面有几个默认的病种,这些病种名字分别为: "ThirstMin","ThirstMax","EnergyMin","SleepMin","SleepMax","Weight","Fever","Cold","Slight","Severe".  
其中 "Slight"与"Severe"分别表示骨折时默认的骨折病名, 除掉这2个表示骨折的病种以外,其余病种效果作用于玩家时,玩家并不会显示出生病状态,这些病种的效果作用于玩家身上取决于RealSurvival中属性值的变化,例如睡眠,口渴度,温度等.  
"ThirstMin" 表示当口渴度低下的时候给予的buff效果 与此相反 "ThirstMax" 表示口渴度饱和状态下给予的buff效果.  
"EnergyMin","SleepMin","SleepMax" 分别表示 体力低下时给予的效果,睡眠低下给予的效果,睡眠饱和给予的效果.  
当玩家负重超过上限时会加上"Weight"的效果,当玩家的体感温度低于正常温度范围则会赋予"Cold"效果,反之玩家体感温度高于正常温度范围则会赋予"Fever"效果. 你的正常(未生病)状态下Debuff来自于以上原因. 温度一直都是被忽略的一个buff来源.  
解决方法如下: [记住要认真修改啊.](https://github.com/SchoolUniform/RealSurvival/wiki/Config.yml)  
  
### Q: 为什么没有中文
A: 1. 将插件的config.yml文件内的 `language: en` 改为 `language: zh`  
2. 删除items/water.yml  
3. 文件重载插件/服务器.  
  
### Q: 为什么一开始温度上不去?  
A:   
方法一:  
1. 打开RandomDay.yml文件  
2. 打开关于生物群系的wiki  
3. 对照wiki配置生物群系的基础温度  
4. 配置每一天的基础温度
5. 重载插件/重启服务器  
  
方法二:  
1. 利用[temperature标签](https://github.com/SchoolUniform/RealSurvival/wiki/DIY-Item_Chinese#the-label-of-temperature)设计几件衣服
2. 给玩家穿.  
  
推荐两种方法都做,因为我没有配置生物群系温度.  
  
### Q: 为什么1.13版本不能白天睡觉?  
A: 这个是真的抱歉... 先停止使用白天睡觉吧.  
  
### Q： 报错`java.lang.NullPointerException: null at com.outlook.schooluniformsama.randomday.RandomDayTask.run(RandomDayTask.java:35)`  
  
A： 这个错误我很早就发现了，懒了一下现在写出来，很抱歉。  
解决方法如下：  
请配置好config.yml中启用世界一栏，确认启用世界中的世界名称都为已存在世界的名称并删除randomday.yml