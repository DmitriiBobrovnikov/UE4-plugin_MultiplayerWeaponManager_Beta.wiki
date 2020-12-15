## Создание кастомного оружия из базового класса

здесь вы узнаете как создать любой вам необходимый тип оружия и его логику работы через плагин

p/s скоро появится документация по огнестрельному оружию из базового класса "BaseWeaponFire"

## !!!!помните что эти события в оружии происходят на стороне сервера!!!! 

* 1.для создания оружия нужно создать новый блупринт класс "BaseWeapon"

![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_7.png)

* 2.для реализации логики при использовании событий (Fire and stopFire из персонажей) нужно переопределить функции с помощью эвентов 
(EventFire and EventEndFire) 

### Скоро появится клиенский эвенты для реализации логики на клиентской части 

![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_8.png)

* 3.для реализации логики при использовании событий (UseSpecifical and StopUseSpecifical) нужно переопределить функции с помощью эвентов 
(EventSpecifical and EventEndSpecifical) 

![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_9.png)


## !!!!помните что эти события происходят на стороне сервера!!!! 


# параметры и их настройка

* 4.заполните базовые настройки для оружия заполнить настройки можно в ручную и с помощью таблицы
  без таблицы:

> Weapon type: - нужен для определения сокета а также возможно использовать для определения типа анимации и тд
> для получения данных в коде можно использовать функцию (GetWeaponType) в оружии а также из компонента

>![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/GetWeaponType.png)

> следующей цепочкой (GameWeaponManager->GetCurrentWeapon->GetWeaponType)
> ## !!! не работает при переопределении эвента без CallParent Function  

> CoolDownTime: - Время в секундах обозначает сколько будет продолжатся cooldown до возможности повторного использования оружия 
> можно получить значения при обращении к переменной CoolDownTime

>![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/CoolDownTime.png)

> ## !!! не работает при переопределении эвента без CallParent Function 

> CoolDownFightReset: - Время в секундах при котором после завершения использования оружия, отчитывает время до завершения режима боя
> который начинается после использования оружия 
> статус "В Бою" можно получить при вызове функции (Get Is Fight)

>![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/GetIsFight.png)

> можно получить значения при обращении к переменной CoolDownTimeFightReset

>![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/CoolDownTimeFightReset.png)

> ## !!! не работает при переопределении эвента без CallParent Function  

> Damage Наносимый урон при попадании по цели 
> можно получить значения при обращении к переменной Damage

>![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Damage.png)

> ## !!! пока наносит либо при использовании любых функции (Applay damage) или же в наследниках класса BaseFireWeapon см инструкцию к BaseFireWeapon

> CurrentAmmo текущие количество патронов в оружии
> патроны отнимает самостоятельно при использовании на эвент Fire CallParent Function  
> можно получить значения при обращении к переменной CurrentAmmo

>![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/CurrentAmmo.png)


смотри картинку ниже
![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_19.png)

  С таблицей
 
> в настройках оружия установить галочку в положение включено в переменной "IsUseDataTable"
> появится возможность поставить таблицу и ее элемент в переменную "WeaponData" при этом остальные параметры станут не активными
> создайте ассет DataTable с типом таблицы Weapon 

> ![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_20.png)

> заполните его по аналогии с параметрами выше
> ## p/s на данный момент таблица не полная по этому предпочтительнее использовать параметры класса

> ![preview](https://github.com/DmitriiBobrovnikov/UE4-plugin_MultiplayerWeaponManager_Beta/blob/gh-pages/Screenshots/Screenshot_21.png)

