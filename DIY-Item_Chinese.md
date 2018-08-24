# DIY Item  

在开始之前,你必须了解一些自定义物品的指令,使用如下指令即可查看与自定义物品有关的指令的帮助.  
 **`/rs help item`** 


首先,我们手上必须拿着一个物品,你可以拿任意一个物品在手上.然后你就可以使用DIY物品的指令对手上的物品进行DIY.  
你只需要知道一些RealSurvival中的标签.  

    label:
      split: "=>"
      labels:
        - "Thirst:Thirst"
        - "Sleep:Sleep"
        - "Energy:Energy"
        - "Weight:Weight"
        - "Illness:IllnessName"
        - "Treatable:Treatable"
        - "DrugEffect:Drug Effect"
        - "Temperature:Temperature"
        - "IllnessProbability:Illness Probability"
        - "MedicineDuration:Medicine Duration"
        - "Hungr:Hungry"
        - "Strainer:Strainer"
  
### The label of `Thirst`,`Sleep`,`Energy` and `Hungr`
如果你想让你手上的物品能让你不再口渴,你可以用下面的指令:  

`/rs item lore %thirst% %split% 100%`.  

右击后你将会发现你已经不再口渴了.  
`Sleep`,`Energy` 以及`Hungery`与'thirst' 标签一样 ,你可以用以下指令来让你不再困,不再乏力,不再饥饿:  

    /rs item lore %sleep% %split% 100%
    /rs item lore %energy% %split% 100%
    /rs item lore %hungery% %split% 20
  
这一类标签的指令格式如下:  
  
    /rs item lore [label] %split% [a number]%
    /rs item lore %hungery% %split% [a number]  
  
tip: [label] 是 `%sleep%`,`%energy%` 或者 `%thirst%`  
  
### The label of `DrugEffect`, `MedicineDuration` and `Treatable`  
当你生病的时候你需要吃一些药来缓解你的病情,这里有个方法能让你自定义自己的药物.  
制作药品我们需要这两个标签同时使用,即这两个标签在同一个物品上,这两个标签为`MedicineDuration`以及`DrugEffect`,标签含义分别为药物持续时间以及药物效果.    
你可以用以下的指令做一个简单的药物:  
  
    /rs item lore %drugeffect% %split% 0.1%
    /rs item lore %medicineduration% %split% 60  
  
这两个指令能创建一个每秒治愈0.1%且持续60秒的药物.  
  
现在,你有一个简单的药物,在这药物的基础上加上这个标签来指定药物所针对的病种: `Treatable`. 让我们输入这串指令:  
  
    /rs item lore %treatable% %split% cold;fever  
  
这时你手上的药物只对 `cold` 以及 `fever`有效.

这里是这一类标签的指令格式:  
  
    /rs item lore %drugeffect% %split% [一个数字]%
    /rs item lore %medicineduration% %split% [一个数字]
    /rs item lore %treatable% %split% [病种1];[病种2];[...];[病种n]
  
  
<audio controls="controls">
  <source src="http://m10.music.126.net/20180417133717/f05be8bc6c4d7e8449b49673d936e73b/ymusic/6ca5/3d32/f43b/147399e3042530046ffbbcbb1965ac83.mp3" type="audio/mp3" />
<embed height="100" width="100" src="http://m10.music.126.net/20180417133717/f05be8bc6c4d7e8449b49673d936e73b/ymusic/6ca5/3d32/f43b/147399e3042530046ffbbcbb1965ac83.mp3" />
</audio>  
  
### The label of `Weight`  
`Weight` 标签能设定一个物品的重量.  
这个标签的指令格式如下:  
  
    /rs item lore %weight% %split% [a number]  
  
如果你想让你手上的物品的重量为2,那么使用以下指令:  
  
  /rs item lore %weight% %split% 2  
  
### The label of `Strainer`  
这个标签的指令格式为:  
  
    /rs item lore %strainer% %split% [a number]  
  
这个标签能设定当前物品的耐久度,主要用途是净化污水.  
  
### The label of `Illness` and `IllnessProbability`  
如果你想让一个物品能使你生病,不妨试试这个:  
  
    /rs item lore %illness% %split% cold;fever  
    /rs item lore %illnessprobability% 20%  
  
如果你使用了这个物品你将有 20% 的几率感冒并且有 20% 的几率发烧.  
这类抱歉的格式如下:  
  
    /rs item lore %illness% %split% [illness1's name];[illness2's name];[...];[illness3's name]  
    /rs item lore %illnessprobability% [a number]%
  
### The label of `Temperature`
**这类标签只作用于副手栏与装备栏.**  
**当这类标签作用于普通物品时, 会使物品拥有给FURNACE类型工作台增加温度的效果, 具体用法为手上拿着具有此标签的普通物品右击FURNACE类型工作台的主方块**  
格式为:   
  
    /rs item lore %temperature% %split% [a number]%  
  
或者是如下:  
  
    /rs item lore %temperature% %split% [数字1]% -- [数字2]%  
    这个指令主要是给衣服之类用的, 数字1一般小于数字2, 在更新玩家温度的时候,插件会根据玩家最适温度范围和温度加成范围计算出最适温度  
  
如果你用如下的指令:  
  
    /rs item lore %temperature% %split% 120%  
  
然后将这个物品装备到装备栏,你的体感温度将会增加  
  
### "EffectName"  
  
格式为:  
  
    /rs item lore %effectname% %split% [illness's name]  
  
主要用途为使用改物品时获得病种的效果而不得病.  
举个例子:  
  
    /rs item lore %effectname% %split% SleepMin  
  
用完这句话后,你手中的物品被使用时,使用者会获得"SleepMin"这个病种的效果而不会得病