# Создание кастомного оружия из базового класса

# !!!!помните что эти события в оружии происходят на стороне сервера!!!! 

* 1.для создания оружия нужно создать новый блупринт класс "BaseWeapon"

![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_7.png)

* 2.для реализации логики при использовании событий (Fire and stopFire из персонажей) нужно переопределить функции с помощью эвентов 
(EventFire and EventEndFire) 

## Скоро появится клиенский эвенты для реализации логики на клиентской части 

![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_8.png)

* 3.для реализации логики при использовании событий (UseSpecifical and StopUseSpecifical) нужно переопределить функции с помощью эвентов 
(EventSpecifical and EventEndSpecifical) 

![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_9.png)


## !!!!помните что эти события происходят на стороне сервера!!!! 