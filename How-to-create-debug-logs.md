# How to create debug logs in e2iPlayer


**1.** Go to the E2iPlayer configuration by pressing the menu button on the home screen
![screenshot_20250824171147](https://github.com/user-attachments/assets/cd5edb7e-45ad-46fc-b39a-d3b881dcbaa5)

---

**2.** In the settings, you have to scroll down to the **OTHER SETTINGS** section.

---

**3.** There you will find the option **"Debug logs"** with the following selection options:
`"No"` `"Yes, to console"` `"Yes, to file /hdd/iptv.dbg"` `"Yes, to file /tmp/iptv.dbg"` `"Yes, to file /home/root/home/logs.dbg"`
![screenshot_20250824171650](https://github.com/user-attachments/assets/994396cd-c255-43a1-afd1-256fbd5a7f5d)

---

**4.** Select one of these options: `"Yes, to file /hdd/iptv.dbg"` `"Yes, to file /tmp/iptv.dbg"` `"Yes, to file /home/root/home/logs.dbg"`

---

**5.** Save configuration by pressing green button **"Save"**

---

**6.** Exit from configuration and make all steps needed to reproduce your problem

---

**7.** Now you will find the iptv.dbg file on your box under the set directory (/hdd/iptv.dbg; /tmp/iptv.dbg; /home/root/logs/iptv.dbg).
You can copy the created Log via FTP (WinSCP or FileZilla) to your PC.
<img width="910" height="582" alt="dbgfile" src="https://github.com/user-attachments/assets/0aa79362-a1da-4160-9355-1452218ecfa8" />

---

**8.** Now you can upload this file to your [GitHub Issue](https://github.com/oe-mirrors/e2iplayer/issues) or the forum to get help.

---
---

# How to create debug logs in Enigma2

### For further assistance, it may be necessary to provide an enigma2 debug log in addition to the iptv.dbg log. I will briefly explain how to create this here.

This example shows how to activate the log in the current openATV image. This may look slightly different in other images, but should be similar in principle.

**1.** --> Menu
 
**2.** --> Setup
 
**3.** --> System
 
**4.** --> Logs Settings
 
**5.** --> Setting **Enable debug logs** set to **Enabled**

NOTE: ⚠️ After activating the debuglog you must restart the box.

The Log can be found in `/home/root` or `/home/root/logs`. You can copy the created Log via FTP (WinSCP or FileZilla) to your PC.
### 1. 
![debug1](https://github.com/user-attachments/assets/10f01f99-088a-4c5a-a59c-70ddd4348a8b)
### 2. 
![debug2](https://github.com/user-attachments/assets/3e4c3b3f-c49e-4a2c-9ee6-f0067b7fa692)
### 3. 
![debug3](https://github.com/user-attachments/assets/909c65fe-98a2-4b2c-86b0-89d96ee3d851)
### 4. + 5. 
![debug4](https://github.com/user-attachments/assets/4e6ea5bd-83fd-4b6e-afc3-547f5ee22731)



