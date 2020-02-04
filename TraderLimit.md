With the version 1.4 of FlashPlus, you can set a limit on any trader you want.
To use this feature you need 2 things : 
First, enable/set true `tradersReusable` in your pixelmon.hocon
Second, enable/set true `traderlimit` in your /config/FlashPlus/config.cfg
(You can reload FlashPlus with /flashplus reload)
Now, by default, when a player make a trade with a trainer, it will despawn after a trade
If you want to set unlimited use, do the following command : `/traderlimit 0` when looking at the Trader
If you want to set X use, do `/traderlimit X`
