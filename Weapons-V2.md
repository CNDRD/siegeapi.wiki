
## *class* siegeapi.**Weapons()**  

### Attributes  
* **all** *`WeaponsGameMode`*  
* **casual** *`WeaponsGameMode`*  
* **ranked** *`WeaponsGameMode`*  
* **unranked** *`WeaponsGameMode`*  
* **newcomer** *`WeaponsGameMode`* _(Added in v2.0.3)_  

***

## *class* siegeapi.**WeaponsGameMode()**  

### Attributes  
* **primary** *`list[Weapon]`*  
* **secondary** *`list[Weapon]`*  

***

## *class* siegeapi.**Weapon()**  
* **name** *`str`* ⇒ E.g.: `'FMG-9'`  
* **kills** *`int`*  
* **headshots** *`int`*  
* **hs_accuracy** *`float`*  
* **rounds_played** *`int`* ⇒ Percentage from the total rounds played  
* **rounds_won** *`int`* ⇒ Percentage from the total rounds played  
* **rounds_lost** *`float`* ⇒ Percentage from the total rounds played  
* **rounds_with_kill** *`float`* ⇒ Percentage from the total rounds played  
* **rounds_with_multi_kill** *`float`* ⇒ Percentage from the total rounds played  
* **image_url** *`str`* E.g.: `https://staticctf.akamaized.net/.../AUG_A3.png`  
* **type** *`str`* ⇒ E.g.: `'Submachine Gun'`  
