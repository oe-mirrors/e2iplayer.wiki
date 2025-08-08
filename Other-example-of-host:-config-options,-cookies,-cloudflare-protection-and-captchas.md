A user asked me to fix new version of a spanish host [https://dixmax.com/](https://dixmap.com/).
I take this occasion to show how to manage some elements we find in sites: login, cloudflare protection and captchas.

1. * **Previous version of dixmax**

I start from previous version of dixmax host
🔗[hostdixmax.py](https://github.com/maxbambi/e2iplayer/-/wikis/uploads/b88fef0d6c59c4b8d747943959d3f907/hostdixmax.py). Section are similar to other hosts, but I would like to show you how config options are written

```
###################################################
# Config options for HOST
###################################################
config.plugins.iptvplayer.dixmax_login     = ConfigText(default = "", fixed_size = False)
config.plugins.iptvplayer.dixmax_password  = ConfigText(default = "", fixed_size = False)

def GetConfigList():
    optionList = []
    optionList.append(getConfigListEntry(_("login"), config.plugins.iptvplayer.dixmax_login))
    optionList.append(getConfigListEntry(_("password"), config.plugins.iptvplayer.dixmax_password))
    return optionList
###################################################
```

In this way, you can access config options via blue button and enter login and password.
This settings are saved in enigma2 general settings file.

2. **Building main menu**

When you type [https://dixmax.com/](https://dixmap.com/) in a browser you have two possibilities:

* Browser is redirected to [https://dixmax.com/login.php](https://dixmap.com/login.php) and asks you to login
* If it is not first time you access to dixmax and previously you have checked "remember", you can browse home page [https://dixmax.com/v2/](https://dixmap.com/v2/)


I want to copy exactly the behavior of browser in function `listMain`



thx for this original Text to [Maxbambi](https://gitlab.com/maxbambi/e2iplayer/-/wikis/Other-example-of-host:-config-options,-cookies,-cloudflare-protection-and-captchas)