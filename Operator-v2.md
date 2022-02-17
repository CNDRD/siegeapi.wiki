
## *class* siegeapi.**Operator()**  

### Attributes  
* **wins** *`int`*  
* **losses** *`int`*  
* **kills** *`int`*  
* **deaths** *`int`*  
* **headshots** *`int`*  
* **melees** *`int`*  
* **dbnos** *`int`*  
* **xp** *`int`*  
* **time_played** *`int`*  
* **atkdef** *`str`* ⇒ `'attacker'` or `'defender'`  
* **icon** *`str`* ⇒ Imgur .png URL  
* **unique_stats** *`dict[str: dict[str: int | str]]`*  

### Methods  
* **get_dict() -> dict[str: str | int]**  
  * Returns `vars(self)` *[(vars Python docs)][vars_official_docs]*  

[vars_official_docs]: https://docs.python.org/3/library/functions.html#vars  
