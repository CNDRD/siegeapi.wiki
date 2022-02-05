
|       Parameter       |  Type  |                       Info                       |
|:---------------------:|:------:|:------------------------------------------------:|
|         email         | string |          Ubisoft account email address           |
|       password        | string |             Ubisoft account password             |

### `.close()`  
Closes the [`Auth`](#auth) session  

### `.get_player(name=None, platform=None, uid=None) -> Player`  
Either `name` or `uid` must be given, but not both  
Returns one instance of [`Player`](#player) that matches either `name` or `uid`   

### `.get_player_batch(self, platform, names=None, uids=None) -> PlayerBatch:`  
Returns a [`PlayerBatch`](#playerbatch) of players' data according to the given lists of `names` and/or `uids`  
