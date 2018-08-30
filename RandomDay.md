At First, I will tell you that RandomDay is not done.  
But it is the core of RealSurvival's temperature system.  
This is default RandomDay's config.  
  
        setting:  
          #check time per n tick
          tick: 600
          temperature-fix:
            #temperature will sub n℃ per tick in night
            night: -0.00001
            #temperature will add n℃ per tick in day
            day: 0.00001
            #temperature will sub n℃ in rain
            rain: -1.2
            #temperature will sub n℃ per high
            high: -0.00166667
          #the base temperature in biome
          #Maybe you need Wiki?(https://minecraft.gamepedia.com/Biome)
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
  
When you run server at the first, RealSurvival will initialize RandomDay's data about world enable in RealSurvival.  
And this will add to the config of RandomDay:  
  
        setting:  
          [world's name]:
            season:
              spring:  
                #The season's duration.Unit: day
                duration: 10.0
                #Participation in temperature's computing
                humidity: 10.0--20.0  
                #Don't mind this.
                wind-speed: 10.0--20.0
                #Don't mind this.
                frequency: 10.0--20.0
                #The basic temperature about this day.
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
