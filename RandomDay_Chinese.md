首先我要说明的是,RandomDay是一个还未完成的功能.  
但是它目前是RealSurvival中的温度系统的核心.  
这是默认的配置.  
  
        setting:  
          #每n tick检查一次时间
          tick: 600
          temperature-fix:
            #在晚上温度将改变n℃每tick.
            night: -0.00001
            #在白天温度将改变n℃每tick.
            day: 0.00001
            #在雨天温度将改变n℃.
            rain: -1.2
            #每一格方块高度温度将改变n℃.
            high: -0.00166667
          #生物群系的基本温度
          #对着Wiki改吧?(https://minecraft-zh.gamepedia.com/index.php?title=%E7%94%9F%E7%89%A9%E7%BE%A4%E7%B3%BB&variant=zh)
          biome-temperature:
            ocean: 1.0
            plains: 1.0
            desert: 1.0
            extreme_hills: 1.0
            forest: 1.0
            taiga: 1.0
            swampland: 1.0
            river: 1.0
            hell: 1.0
            sky: 1.0
            frozen_ocean: 1.0
            frozen_river: 1.0
            ice_flats: 1.0
            ice_mountains: 1.0
            mushroom_island: 1.0
            mushroom_island_shore: 1.0
            beaches: 1.0
            desert_hills: 1.0
            forest_hills: 1.0
            taiga_hills: 1.0
            smaller_extreme_hills: 1.0
            jungle: 1.0
            jungle_hills: 1.0
            jungle_edge: 1.0
            deep_ocean: 1.0
            stone_beach: 1.0
            cold_beach: 1.0
            birch_forest: 1.0
            birch_forest_hills: 1.0
            roofed_forest: 1.0
            taiga_cold: 1.0
            taiga_cold_hills: 1.0
            redwood_taiga: 1.0
            redwood_taiga_hills: 1.0
            extreme_hills_with_trees: 1.0
            savanna: 1.0
            savanna_rock: 1.0
            mesa: 1.0
            mesa_rock: 1.0
            mesa_clear_rock: 1.0
            void: 1.0
            mutated_plains: 1.0
            mutated_desert: 1.0
            mutated_extreme_hills: 1.0
            mutated_forest: 1.0
            mutated_taiga: 1.0
            mutated_swampland: 1.0
            mutated_ice_flats: 1.0
            mutated_jungle: 1.0
            mutated_jungle_edge: 1.0
            mutated_birch_forest: 1.0
            mutated_birch_forest_hills: 1.0
            mutated_roofed_forest: 1.0
            mutated_taiga_cold: 1.0
            mutated_redwood_taiga: 1.0
            mutated_redwood_taiga_hills: 1.0
            mutated_extreme_hills_with_trees: 1.0
            mutated_savanna: 1.0
            mutated_savanna_rock: 1.0
            mutated_mesa: 1.0
            mutated_mesa_rock: 1.0
            mutated_mesa_clear_rock: 1.0  
  
当你运行一次服务器后,将会生成关于在RealSurvival中启用的世界的配置.  
这些配置将会添加到RandomDay的配置文件中:  
  
        setting:  
          [世界的名称]:
            season:
              spring:  
                #这一季节持续的天数
                duration: 10.0
                #参与计算温度
                humidity: 10.0--20.0  
                #不用在意这个
                wind-speed: 10.0--20.0
                #不用在意这个
                frequency: 10.0--20.0
                #这一天的基础温度
                base-temperature: 10.0--20.0
              summer:
                duration: 10.0
                humidity: 10.0--20.0
                wind-speed: 10.0--20.0
                frequency: 10.0--20.0
                base-temperature: 10.0--20.0
              autumn:
                duration: 10.0
                humidity: 10.0--20.0
                wind-speed: 10.0--20.0
                frequency: 10.0--20.0
                base-temperature: 10.0--20.0
              winter:
                duration: 10.0
                humidity: 10.0--20.0
                wind-speed: 10.0--20.0
                frequency: 10.0--20.0
                base-temperature: 10.0--20.0
