# rp_bangclaw_optisat VMF
(EN) rp_bangclaw_optisat VMF file and content files for community.

(RU) rp_bangclaw_optisat VMF-файл и файлы контента для сообщества.

Steam:
- https://steamcommunity.com/sharedfiles/filedetails/?id=3300816330

---

Base VMF descritption | Базовое описание VMF
- https://steamcommunity.com/workshop/filedetails/discussion/3300816330/4517758247950300476/

---

Additional VMF descritption | Дополнительное описание VMF

(EN)

- The VMF file has the _UM postfix as a reminder to change its name to yours. Don't use the name of the original or optimized map.
- You may want to use VVIS++ to speed up VVIS compile time.
- In case you didn't read / forgot the basic description:
  - don't compile on "Fast"
  - don't use `-notjunc`
  - compile VRAD with: `-final -StaticPropLighting`
  - pack your content into BSP
    - sounds, scripts and fixed models may not pack automatically, so you may need to pack them manually
- If you don't understand how current optimization works / are going to change the map drastically, remove Hints, Areaportals, Occluders, AND Visclusters.
  - you may remove them only on parts of the map where your changes are significant
  - removing them will cause some optimization loss, but optimized limits and prop distance optimization will still be there
  - don't forget to replace them with your own properly in case you deleted them
- If you don't want to work with / use cubemaps, delete them (there is a visgroup for that)
  - it may slightly make your map size lighter 
  - deleting them will result in poor/no reflections on your map
- Please, don't delete the stone with the author's name on it
  - you can modify it or place it somewhere else
- You may need to make your own Nav Mesh
- You may delete all AI nodes if you don't need them.

Fixed models by @Stakhowsky

Original map by @PettZon: https://steamcommunity.com/sharedfiles/filedetails/?id=111863064
 
(RU)

- Файл VMF имеет постфикс _UM, который служит напоминанием о необходимости изменить его название на своё. Не используйте название исходной или оптимизированной карты. 
 - Возможно, вам пригодится VVIS++, чтобы ускорить компиляцию VVIS. 
 - На случай, если вы не прочитали или забыли базовое описание: 
  - не компилируйте на «Fast» 
  - не используйте `-notjunc`
  - компилируйте VRAD с параметрами: `-final -StaticPropLighting`
  - упакуйте свой контент в BSP
    - звуки, скрипты и исправленные модели могут не упаковываться автоматически, поэтому вам может потребоваться упаковать их вручную
- Если вы не понимаете, как работает текущая оптимизация, или собираетесь внести существенные изменения в карту, удалите Hints, Areaportals, Occluders И Visclusters. 
  - их можно удалить только на тех участках карты, где изменения будут значительными
  - их удаление приведёт к некоторой потере в оптимизации, но оптимизированные лимиты и оптимизация расстояния видимости объектов сохранятся
  - не забудьте правильно заменить их на свои, если вы их удалили
- Если вы не хотите работать с кубическими картами или использовать их, удалите их (для этого есть визгруппа). 
  - это может немного облегчить вес вашей карты
  - если их удалить, на карте не будет отражений или они будут плохими
- Пожалуйста, не удаляйте камень с именем автора
  - вы можете изменить его или разместить в другом месте
- Вам может потребоваться создать собственную навигационную сетку
- Вы можете удалить все навигационные узлы, если они не требуются.

Исправленные модели от @Stakhowsky

Оригинальная карта от @PettZon: https://steamcommunity.com/sharedfiles/filedetails/?id=111863064 
