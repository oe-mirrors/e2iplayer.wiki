**Template of a generic host**

The attached file contains a template of a new python source file for adding a new host, with libraries in e2iplayer project. 🔗[hostTemplate.py](https://github.com/oe-mirrors/e2iplayer/blob/3e823ece1f6bd02fde053803957221de9c21596c/Wiki-Files/hostTemplate.py)

**Adding a host (HelloWorld)**

These are the operations needed to add a new host to e2iplayer and test if it is working.

1. **Needed files.**

Every host is related with 5 files:

* a python file called `hostnameofhost.py` in folder `IPTVPlayer/hosts`

* a png image called `nameofhostlogo.png`  in folder `IPTVPlayer/icons/logos` that contains the logo of host: the size of image is 120x40 and it is suggested an indexed palette to manage transparency
* 3 png images called `nameofhost100.png`, `nameofhost120.png`, `nameofhost135.png`  in folder `IPTVPlayer/icons/PlayerSelector`, that are the squared images to select host in GUI: the number represents their size.

You need also to add lines to three files:

* in folder `IPTVPlayer/hosts` add a line `hostnameofhost` to file `list.txt` and add `"hostnameofhost": "https://mainurlofhost/"` to dict in file `aliases.txt`. It is useful but not mandatory to keep alphabetical order of lines.
* if you want to add host to groups in e2iplayer, you can edit file `IPTVPlayer/hosts/hostgroups.txt`. If host doesn't belong to any group, it can be found in group 'All' and it can be added in groups by menu settings in GUI.

In attached zip there are files to simulate a dummy host (called HelloWorld as every first program in every language)
🔗[hosthelloworld.zip](https://github.com/oe-mirrors/e2iplayer/blob/3e823ece1f6bd02fde053803957221de9c21596c/Wiki-Files/hosthelloworld.zip)

2. **Reboot of GUI**

After you have copied and edit files, you can reboot enigma2 GUI.

3. **Test and debug errors**

Now you can see if it is all ok or if errors occur.
Development can't go on, without reading log file. To create a log file, click on the setting icon in first screen and select 'Yes, in file iptv.dbg' at last item of list, 'Debug log file'

4. **Opening host**

If complilation is ok, you will be able to find host among groups and icons and open it.
If errors occur in navigation, as usual you can read them in log.
For every change in source files, you need to reboot GUI...
![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191112173449](https://github.com/user-attachments/assets/00912209-0867-4be4-8c81-f0a89e1bbb55)
![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191112173514](https://github.com/user-attachments/assets/2a2fe9d8-3f3e-4530-8081-4008aee04ba1)
![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191112174649](https://github.com/user-attachments/assets/1acf1e98-66f0-445c-b100-afc815c14e1c)

**Now you can go on**
[Let's go to code a real host](https://github.com/oe-mirrors/e2iplayer/wiki/A-more-complex-example-of-host-:-building-item-lists-from-HTML)



thx for this Text to [Maxbambi](https://gitlab.com/maxbambi/e2iplayer/-/wikis/Adding-a-new-host-in-E2iplayer)
