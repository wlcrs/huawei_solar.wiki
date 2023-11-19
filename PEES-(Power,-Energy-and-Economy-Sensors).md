Dear forum<br>
The time has come where I "dare" to share my work with those of you who might be interested. I have created a series of sensors for Home Assistant that work together with the Huawei Solar integration developed by wlcrs and MTrab's Energy Data Service integration.

The sensors will give you the real energy flows between your home, the solar panel, the battery and the grid. They will be able to keep track of how much energy and how much money you are saving - both on your system and on your battery. There are sensors that keep track of your current purchase from the grid against what you would otherwise have purchased, including charging and discharging the battery and what you would have received for the sale of the production you send directly to the battery.

All in all, these sensors allow you to accurately track how much you have saved and when your system is paid off. I have created a fairly thorough README.

Not much is currently made of the "graphical" output in the form of graphs etc. It has not been my focus.

However, it comes with some caveats. 1) I am not a programmer nor am I a super user in Home Assistant / YAML. 2) I have up to this point struggled with the summation in the energy_yield_total sensor, I believe it's fixed (with an availability sensor), but I'm not 100% sure. The issue resulted in utility meters "jumping" if/when the on of the input sensor (inverters) would go "unavailable". 3) It's a lot of (but simple) sensors, so I don't know if it could affect your machine's performance. There is probably more..., but I think you get the idea.

Of course, I welcome criticism and constructive input - I'd love to hear what you think and if it can be used, but I am and will remain a "happy amateur". 

Most importantly, TAKE A COMPLETE BACKUP before you start. Then you can always roll it all back.

Link to my "projects": [https://github.com/JensenNick?tab=repositories](https://github.com/JensenNick?tab=repositories)

Have fun!

Kind regards
Nick Jensen

PS: In addition to the above, there is also input for automations to limit exports when the electricity price is low and reset when the price rises again. There is also a README here.