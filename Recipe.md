  
> 目录  
> * [配方](#配方)  
>   * [配方种类](#配方种类)  
>   * [配方配置文件](#配方配置文件)  
>     * [`CRAFT_TABLE`类配方配置文件](#`CRAFT_TABLE`类配方配置文件)  
>     * [`FURANCE`类配方配置文件](#`FURANCE`类配方配置文件)  
>   * [制作配方集](#制作配方集)  
>     * [准备材料](#准备材料)  
>     * [制作方法](#制作方法)  
>     * [配方阅读界面说明](#配方阅读界面说明)  
  

# 配方  
  
**对应版本: RealSurvive 0.4.4**  
注: 老版本的配方配置文件可能会与之相对应  
  
## 配方种类  
配方种类与Config中机器类型对应, 目前有两种:  
`CRATF_TABLE` - 4*4工作台  
`FURNACE` - 熔炉类工作台  
在插件读取配方文件过程中,   
在配置文件路径`~\RealSurvival\recipe\crafttable` 下面的文件(包括子目录里的文件)都会被识别为`CRAFT_TABLE`类配方;  
在配置文件路径`~\RealSurvival\recipe\furnace` 下面的文件(包括子目录里的文件)都会被识别为`FURNACE`类配方.  
  
## 配方配置文件  
  
### `CRAFT_TABLE`类配方配置文件  
  
        #配方名
        recipe-name: test1
        #机器名
        machine-name: machineName
        #配方要求物品摆放的形状
        #该形状由长度为16的字符串组成, 
        #从头开始, 前4个字符代表4*4工作台的材料区第一行的4个格子
        #第5~8个字符代表的为第二行4个格子,
        #以此类推.
        #' '(空格)字符代表的物品为空,
        #非空格字符对应着materials下对应的物品.
        material-shape: 'A               '
        #在使用该配方制作物品所需要的时间(单位:秒)
        forge-time: 1
        #材料, 与material-shape对应,
        #格式为:
        #materials:
        #  [在material-shape中出现的字符1]: 物品1
        #  [在material-shape中出现的字符2]: 物品2
        #注: 物品为直接用Bukkit里的ConfigurationSection里的set方法保存的ItemStack物品.
        #假设material-shape的值为" A B A C B C B A B"
        #那么在materials的设置应该如下
        #materials:
        #  A: 物品1
        #  B: 物品2
        #  C: 物品3
        materials:
          A:
            ==: org.bukkit.inventory.ItemStack
            v: 2230
            type: DIRT
        #记录产物槽的物品.
        #格式如下:
        #products:
        #  item-0: 物品0
        #  item-1: 物品1
        #  ...(数字一直延续)
        #  item-n: 物品n
        #当前种类产物物品最多为4个, 即n的最大值为3
        products:
          item-0:
            ==: org.bukkit.inventory.ItemStack
            v: 2230
            type: ENCHANTED_BOOK
            meta:
              ==: ItemMeta
              meta-type: ENCHANTED
              stored-enchants:
                LUCK: 3
  
### `FURANCE`类配方配置文件  
  
        #配方名
        recipe-name: test2
        #机器名
        machine-name: machineName2
        #配方要求物品摆放的形状
        #该形状由长度为6的字符串组成, 
        #从头开始, 前3个字符代表熔炉类工作台的材料槽第一行的3个格子.
        #其余字符代表材料槽后一行的3个格子.
        material-shape: 'A     '
        #在使用该配方制作物品所需要的时间(单位:秒)
        #只有当该熔炉周围方块温度超过了min-temperature中设定的最小温度,
        #才会被记录为有效的制作时间.
        forge-time: 1
        #在应用此配方时, 熔炉周围的温度不能超过的最大值
        max-temperature: 100.0
        #在应用此配方时, 熔炉周围的温度必须超过的最小值
        min-temperature: -99.0
        #材料, 与material-shape对应,
        #格式为:
        #materials:
        #  [在material-shape中出现的字符1]: 物品1
        #  [在material-shape中出现的字符2]: 物品2
        #注: 物品为直接用Bukkit里的ConfigurationSection里的set方法保存的ItemStack物品.
        #假设material-shape的值为" A B A C B C B A B"
        #那么在materials的设置应该如下
        #materials:
        #  A: 物品1
        #  B: 物品2
        #  C: 物品3
        materials:
          A:
            ==: org.bukkit.inventory.ItemStack
            v: 2230
            type: DIRT
        #记录产物槽的物品.
        #格式如下:
        #products:
        #  item-0: 物品0
        #  item-1: 物品1
        #  ...(数字一直延续)
        #  item-n: 物品n
        #当前种类产物物品最多为4个, 即n的最大值为3
        products:
          item-0:
            ==: org.bukkit.inventory.ItemStack
            v: 2230
            type: ENCHANTED_BOOK
            meta:
              ==: ItemMeta
              meta-type: ENCHANTED
              stored-enchants:
                LUCK: 3
  
## 制作配方集  
  
### 准备材料  
  
**必须在游戏中进行**  
* 书与笔
  
### 制作方法  
  
1. 打开**书与笔**, 在第一页写上`[RS.ALBUM]`  
2. 翻到第二页, 写上想显示的配方数量的[配方种类](#配方种类), 每个占一行, 最多写7个, 即7行  
3. 翻到第三页, 写上想显示的配方数量的**配方名**, 每个占一行, 最多写7个, 即7行, 并且与第二页中所写的[配方种类](#配方种类)想对应  
4. 保留页数为3页, 并且签名使**书与笔**变为**成书**  
  
### 配方阅读界面说明  
  
若成书内的内容有效, 配方且存在, 就会打开带有对应配方**第一个产物**的3*9的界面, 点击产物, 即可查看相对应的配方, 在第45格会产生带有配方详细信息的物品, 以供浏览, 在该界面随意右击一个界面内的物品, 即可查看配方所对应的机器在世界中的摆放方式.
