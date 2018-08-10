有没有人提供英文翻译的...  
更新时间： 2018年8月10日13：00

        language: zh_CN
        #发送title的时候是否带上前缀
        enable-prefix-in-title: false
        #/rs state 指令的冷却时间, 单位 trick. 20 trick = 1 s 
        state-cd: 600
        #Enable worlds
        #在以下世界中启用
        worlds:
          - world
          - world_nether
          - world_the_end
        #Create a random data when a new player join server
        #创建一个随机的玩家存档,当一个新玩家加入服务器
        create-random-data:
          enable: false
          min: 0
          max: 10
        #Set a player's state when the player was death.
        #"sleep" is set the death player's sleep number of the max sleep's 20%
        #"thirst" and "energy" as same as "sleep"
        #"temperature" is set the death player's temperature of a number that you want
        #If "illness"  was true ,It will remove the player's illness.
        #在玩家死亡的时候重置一个玩家的数据
        #sleep代表设置睡眠度,thirst和energy 以及 temperature都一样
        #illness 代表是否清除玩家得病状态
        death:
          enable: true
          sleep-during-the-day: true #是否可以在白天睡觉
          sleep: 20
          thirst: 20
          energy: 20
          temperature: 37
          illness: true
        #"max" is the state's max number
        state:
        # 睡眠
          sleep:
          #是否启用
            enable: true
            #最大数值
            max: 100
            #感觉到累的百分比,例如最大数值为100,mid为0.3,那么在睡眠度在30的时候就会感觉到累
            mid: 0.3
            #这个是感觉到超级累的百分比,和mid一样
            min: 0.15
            #每秒减少多少睡眠度
            sub: 0.05
            #睡觉时每秒增加多少睡眠度
            add: 5
          thirst:
          #口渴
          #大致和睡眠一样
            enable: true
            max: 100
            mid: 0.5
            min: 0.2
            sub: 0.03
          energy:
          #能量
            enable: true
            max: 100
            min: 0.2
            add: 2
            sneaking: 1
            #玩家潜行所消耗的能量
            sprinting: 5
            #玩家跑步所消耗的能量
            jumping: 5
            #玩家跳跃所消耗的能量
            swimming: 3
            #玩家游泳所消耗的能量
          fracture:
          #骨折
            enable: true
            slight:
            #得到的病名，需要在下面注册该病名
              name: Slight
            #轻微骨折,默认是在高3格的地方摔下来有20%的几率轻微骨折
              high: 3
              chance: 20
             #重度骨折,类似轻微骨折
            severe:
              name: Severe
              high: 6
              chance: 80
              #当收到伤害超过设定的伤害时,有相应几率骨折
            damage: 2
            slight-chance: 10
            severe-chance: 30
          illness:
            enable: true
          weight:
            enable: true
            max: 100
            #这里是原版物品的重量,添加格式(注意大小写)
            #- [物品名]:[数值]
            item:
              - TORCH:0.1
          temperature:
            enable: true
            long: 5
            width: 5
            high: 5
            #上面3个 代表在long*width*high的空间内寻找热源
            #下面代表高级熔炉热源数值的修正
            heat-source-fix: 100.0
            #下面代表热源的热度衰减百分比
            distance-effect: 0.25
            #温度低于多少感冒
            cold: 27
            #温度高于多少发烧
            fever: 33
            #下面是热源方块,添加格式为:(注意大小写)
            # - [方块名]:[数值]
            heat-source:
              - FIRE:0.3
              - TORCH:0.1
              - FLOWING_LAVA:0.5
              - STATIONARY_LAVA:0.5
              - LAVA_BUCKET:0.5
              - WATER:-0.3
              - FLOWING_WATER:-0.3
              - PACKED_ICE:-0.3
              - ICE:-0.3
              - FROSTED_ICE:-0.3
              - SNOW_LAYER:-0.2
              - SNOW:-0.5
         
        #标签设置
        label:
          split: "=>"
          #只能修改' : '之后" " "之前的文本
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
            - "Effect:Effect"
              
        workbenchs:
        #工作台摆放形状
        #下面是自定义工作台,添加格式
        #  - [自定义工作台名称]:[WORKBENCH 与 FURNACE 二选一]
          workbenchs-type:
            - "workbench:WORKBENCH"
            - "furnace:FURNACE"
            - "steamer:FURNACE"
          workbenchs:
          #这里为自定义工作台的详细数据
          #格式为: 
          #[自定义工作台名称]: 
          #    title: GUI标题
          #    main-block: 主要方块名
          #    left-block: 主要方块的左边方块名
          #    right-block: 主要方块的右边方块名
          #    up-block: 上面方块名
          #    down-block: 下面方块名
          #    front-block: 前面方块名
          #    behind-block: 后面方块名
            workbench:
              title: Workbench
              main-block: WORKBENCH
              left-block: BOOKSHELF
              right-block: WORKBENCH
              up-block: FURNACE
              down-block: null
              front-block: null
              behind-block: null
            furnace:
              title: Furnace
              main-block: FURNACE
              left-block: BOOKSHELF
              right-block: WORKBENCH
              up-block: WORKBENCH
              down-block: null
              front-block: null
              behind-block: null
            steamer:
              title: Steamer
              main-block: FURNACE
              left-block: BOOKSHELF
              right-block: WORKBENCH
              up-block: WORKBENCH
              down-block: null
              front-block: null
              behind-block: null

         #每种类型的水净化所需的耐久度,只能改":"之后" " "之前的数值,只能为数值
        strainer:
          - "Seawater:10"
          - "HotLakeWater:10"
          - "HotWater:10"
          - "IceLakeWater:10"
          - "IceSeawater:10"
          - "IceWater:10"
          - "LakeWater:10"
          - "Rainwater:10"
          - "SwampWater:10"
        
        effect:
          food-effects:#原版食物的效果
            foods: #将原版食物的名字放入这里
              - "RAW_CHICKEN"
            effects: #这里为相对应食物的效果,格式为
              RAW_CHICKEN: #foods中写入的食物名
                sleep: 5% #睡眠度 可以为负数
                thirst: 5% #饱和度 可以为负数
                energy: 10 #能量 可以为负数
                has-illness: true #吃下是否会生病
                illnesses: #生病种类写这里面,格式为: "病名:几率"
                  - "Cold:10%"
                  - "Fever:10%"
          mob-effects: #怪物对玩家造成实际伤害时候传染的病种及传染几率,添加格式如下
          #  - 怪物名:病名,几率%;病名2,几率2%;...;病名n,几率n%
            - ZOMBIE:Cold,10%;Ill,20%;Slight,5%
            - WITHER_SKELETON:Cold,20%
            - CREEPER:Cold,10%
            - SKELETON:Cold,20%
            - SPIDER:Cold,10%
            - SLIME:Cold,20%
            - ZOMBIE_PIGMAN:Cold,10%
            - CAVE_SPIDER:Cold,20%
            - WITCH:Cold,10%
            - ZOMBIE_VILLAGER:Cold,20%
            - ENDERMAN:Cold,10%
          illness-effects: #病种,可以自定义,直接在下面添加即可,添加格式
          # - 病名(即该病的名字):效果1,持续时间1,强度1;效果2,持续时间2,强度2;...;效果n,持续时间n,强度n
          #需要注意的是,持续时间是以游戏刻,1秒钟=20刻 
            - ThirstMin:WEAKNESS,130,3;WITHER,30,3
            - ThirstMax:SATURATION,130,1
            - EnergyMin:SLOW,130,1;WEAKNESS,130,3
            - SleepMin:SLOW,130,1;WEAKNESS,130,3
            - SleepMax:SPEED,140,1;DAMAGE_RESISTANCE,130,1
            - Weight:SLOW,300,3
            - Fever:SLOW,130,1;WEAKNESS,130,3;CONFUSION,130,3
            - Cold:SLOW,130,1;WEAKNESS,130,3;CONFUSION,130,3
            - AfterAteWrongMedicine:SLOW,130,1;WEAKNESS,130,3;CONFUSION,130,3
            - Ill:SLOW,130,1;WEAKNESS,130,3;CONFUSION,130,3
            - Slight:SLOW,250,2;WEAKNESS,250,2;CONFUSION,130,3
            - Severe:SLOW,130,1;WEAKNESS,130,3;CONFUSION,130,3
            - Cold:SLOW,130,1;WEAKNESS,130,3;CONFUSION,130,3