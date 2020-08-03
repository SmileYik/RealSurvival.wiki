**对应RealSurvival版本: 0.4.0**  
首先我要说明的是,RandomDay是一个还未完成的功能.  
但是它目前是RealSurvival中的温度系统的核心.  
这是默认的RandomDay的通用世界配置.  
  
        setting:
          #RandomDay每多少tick运行一次(20tick=1秒)
          tick: 600
          #设定每个生物群系的基础修正温度(单位为摄氏度:℃)
          biome:
            OCEAN: 0.0
            PLAINS: 0.0
            DESERT: 0.0
            MOUNTAINS: 0.0
            FOREST: 0.0
            TAIGA: 0.0
            SWAMP: 0.0
            RIVER: 0.0
            NETHER: 0.0
            THE_END: 0.0
            FROZEN_OCEAN: 0.0
            FROZEN_RIVER: 0.0
            SNOWY_TUNDRA: 0.0
            SNOWY_MOUNTAINS: 0.0
            MUSHROOM_FIELDS: 0.0
            MUSHROOM_FIELD_SHORE: 0.0
            BEACH: 0.0
            DESERT_HILLS: 0.0
            WOODED_HILLS: 0.0
            TAIGA_HILLS: 0.0
            MOUNTAIN_EDGE: 0.0
            JUNGLE: 0.0
            JUNGLE_HILLS: 0.0
            JUNGLE_EDGE: 0.0
            DEEP_OCEAN: 0.0
            STONE_SHORE: 0.0
            SNOWY_BEACH: 0.0
            BIRCH_FOREST: 0.0
            BIRCH_FOREST_HILLS: 0.0
            DARK_FOREST: 0.0
            SNOWY_TAIGA: 0.0
            SNOWY_TAIGA_HILLS: 0.0
            GIANT_TREE_TAIGA: 0.0
            GIANT_TREE_TAIGA_HILLS: 0.0
            WOODED_MOUNTAINS: 0.0
            SAVANNA: 0.0
            SAVANNA_PLATEAU: 0.0
            BADLANDS: 0.0
            WOODED_BADLANDS_PLATEAU: 0.0
            BADLANDS_PLATEAU: 0.0
            SMALL_END_ISLANDS: 0.0
            END_MIDLANDS: 0.0
            END_HIGHLANDS: 0.0
            END_BARRENS: 0.0
            WARM_OCEAN: 0.0
            LUKEWARM_OCEAN: 0.0
            COLD_OCEAN: 0.0
            DEEP_WARM_OCEAN: 0.0
            DEEP_LUKEWARM_OCEAN: 0.0
            DEEP_COLD_OCEAN: 0.0
            DEEP_FROZEN_OCEAN: 0.0
            THE_VOID: 0.0
            SUNFLOWER_PLAINS: 0.0
            DESERT_LAKES: 0.0
            GRAVELLY_MOUNTAINS: 0.0
            FLOWER_FOREST: 0.0
            TAIGA_MOUNTAINS: 0.0
            SWAMP_HILLS: 0.0
            ICE_SPIKES: 0.0
            MODIFIED_JUNGLE: 0.0
            MODIFIED_JUNGLE_EDGE: 0.0
            TALL_BIRCH_FOREST: 0.0
            TALL_BIRCH_HILLS: 0.0
            DARK_FOREST_HILLS: 0.0
            SNOWY_TAIGA_MOUNTAINS: 0.0
            GIANT_SPRUCE_TAIGA: 0.0
            GIANT_SPRUCE_TAIGA_HILLS: 0.0
            MODIFIED_GRAVELLY_MOUNTAINS: 0.0
            SHATTERED_SAVANNA: 0.0
            SHATTERED_SAVANNA_PLATEAU: 0.0
            ERODED_BADLANDS: 0.0
            MODIFIED_WOODED_BADLANDS_PLATEAU: 0.0
            MODIFIED_BADLANDS_PLATEAU: 0.0
            BAMBOO_JUNGLE: 0.0
            BAMBOO_JUNGLE_HILLS: 0.0
 
  
当你运行一次服务器后,将会生成关于在RealSurvival中启用的世界的配置.  
**每当你在启用世界列表中加入一个新的世界,请删除randomday.yml让其重新生成配置,或自己手动编辑相关配置**  
这些配置将会添加到RandomDay的配置文件中:  
  
        setting: [..省略..]
        [世界名]:
          SPRING: #春天 设定每个季节相同,若不需要某个季节可以直接删去
            duration: 31 #持续时间, 除duration不需要"/"之外,以下配置都需要"/",以代表一个数字区间(范围)
            humidity: 70/80 #湿度, 此配置的意思是春天时的湿度为70~80之间的一个数. 湿度决定打雷,当湿度>70并下雨时,该世界会打雷.
            wind-speed: 0.6/0.8 #风速, 影响在野外的玩家的速度方向与大小
            wind-frequency: 0.16/0.65 #刮风几率, 每次RandomDay运行时有多少几率刮风
            rain-frequency: 0.56/0.65 #下雨几率, 每次RandomDay运行时有多少几率下雨
            base-temperature: 45/65   #基础温度, 推荐基础温度值在45~65之间, 基础温度值越大, 温度越大,反之越小
            day-temperature: 0.00002/0.00006 #白天时,每tick增长多少温度(℃)
            night-temperature: 0.00002/0.00006 #晚上时, 每tick减少多少温度(℃)
            rain-temperature: 3/6  #下雨时减少多少温度(摄氏度)
          SUMMER: #夏天
            duration: 28
            humidity: 70/80
            wind-speed: 0.6/0.8
            wind-frequency: 0.16/0.65
            rain-frequency: 0.56/0.65
            base-temperature: 45/65
            day-temperature: 0.00002/0.00006
            night-temperature: 0.00002/0.00006
            rain-temperature: 3/6
          AUTUMN: #秋天
            duration: 14
            humidity: 70/80
            wind-speed: 0.6/0.8
            wind-frequency: 0.16/0.65
            rain-frequency: 0.56/0.65
            base-temperature: 45/65
            day-temperature: 0.00002/0.00006
            night-temperature: 0.00002/0.00006
            rain-temperature: 3/6
          WINTER: #冬天
            duration: 17
            humidity: 70/80
            wind-speed: 0.6/0.8
            wind-frequency: 0.16/0.65
            rain-frequency: 0.56/0.65
            base-temperature: 45/65
            day-temperature: 0.00002/0.00006
            night-temperature: 0.00002/0.00006
            rain-temperature: 3/6

