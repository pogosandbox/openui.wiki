# Socket documentation

## Starting

### bot_initialized

Bot is ready. Send user info and initial position. 

`{`
  `username: "username",`
  `player: { level: 1, experience: 600, prev_level_xp: 0, next_level_xp: 1000 },`
  `storage: { max_pokemon_storage: 250, max_item_storage: 350 },`
  `coordinates: [48.856297, 2.297987]`
`}`

### pokemon_settings

Send item_templates related to pokemon settings. Aray of object like that:

`[{"animation_time":[1.666700005531311,0.666700005531311,1.666700005531311,1.833299994468689,0,2.1666998863220215,1.399999976158142,1.4666670560836792],"evolution_pips":1,"stats":{"base_stamina":90,"base_defense":126,"base_attack":126},"height_std_dev":0.08749999850988388,"evolution_ids":[2],"model_scale":1.090000033378601,"quick_moves":[214,221],"type_2":4,"family_id":1,"camera":{"disk_radius_m":0.5723000168800354,"shoulder_mode_scale":0.5,"cylinder_height_m":0.7630000114440918,"cylinder_radius_m":0.3815000057220459},"pokedex_height_m":0.699999988079071,"cinematic_moves":[90,59,118],"candy_to_evolve":25,"weight_std_dev":0.862500011920929,"pokedex_weight_kg":6.900000095367432,"type":12,"pokemon_id":1,"encounter":{"movement_timer_s":10,"collision_head_radius_m":0.27250000834465027,"attack_timer_s":29,"collision_height_m":0.6539999842643738,"collision_radius_m":0.3815000057220459,"movement_type":1,"base_capture_rate":0.1599999964237213,"base_flee_rate":0.10000000149011612,"jump_time_s":1.149999976158142}}, ...]`


