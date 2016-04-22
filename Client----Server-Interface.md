|   Client	|   Server	|
|:-:	|---	|
|   join / create match	|   add player to match create game	|
|   Host: Send settings	|   Validate, save & send settings	|
|   Send positions of own subs in preparation	|   Check & save sub positions => may kick	|
|   Shot on block	|   Validate, process and send status shot tick-wise (1 sec) to players	|
|   Send chat	|   Process chat and send message & log to defined player[s]	|
|   Show match over and stats	|   Send stats and game end info	|
|   Host: restart game	|   Start new game with same players and maybe changed settings	|