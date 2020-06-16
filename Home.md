xpra is used for direct display from remote workstation to your local machine. It's main page is [here](https://xpra.org/).
# Installation in Ubuntu
**1. Install TopIcon plus**

It helps to use a systray application. It is possible to do without it, but if you want to use your start menu, it helps a lot.  I recommend you use [gnome-shell-extensions-top-icons-plus](https://github.com/phocean/TopIcons-plus) for your personal machine. Ubuntu doesn't have a system tray by default.

Its installation follows this (This is only my recommended method, you can still [compile by yourself](https://github.com/phocean/TopIcons-plus#or-compile-it-yourself) to install but I didn't succeed using this):

- If you are using chrome. Please add a gnome extension to your chrome extensions.
- If you haven't added GNOME Shell integration for Chrome, please install according to [here](https://wiki.gnome.org/Projects/GnomeShellIntegrationForChrome/Installation).
- Click the switch on the [extension page](https://extensions.gnome.org/extension/1031/topicons/) from off to on.
- Reload GNOME Shell. YOu can either hit `Alt`+`F2`, type `r`.

**2. Install xpra**

The instructions for adding the stable repository for Ubuntu Bionic are as follows (for other Ubuntu / Debian distributions - change 'bionic' to whatever codename you are using):
```
# install https support for apt (which may be installed already):
sudo apt-get update
sudo apt-get install apt-transport-https
# add Xpra GPG key
wget -q https://xpra.org/gpg.asc -O- | sudo apt-key add -
# add Xpra repository
sudo add-apt-repository "deb https://xpra.org/ bionic main"
# install Xpra package
sudo apt-get update
sudo apt-get install xpra
```

# Usage

**1. Create xpra session**

Open a terminal and ssh to your remote machine. type
`xpra start`
 Make sure xpra starts a session by typing "xpra list`  You should see the session it tells you it is creating.  

**2. Open xpra**

**3. Connect to remote via xpra**

Hit connect on the xpra main window. 

Choose "SSH -> SSH" mode.   For proxy, type in your username jfan97  @ ssh.ae.gatech.edu.   For server choose your workstation, ae-scml-406093.ae.gatech.edu.   

Click connect.   

It should pop up windows for your passwords and the two factor authentication for ssh.ae.gatech.edu.   

When you connect successfully, it will say
"Handshake Complete".   

You can minimize the xpra window now.

**4. Start remote application**

If you have installed TopIcon plus, you should see a X icon in the top of the desktop.
![image](uploads/b2e1f19eda4d421275c785393cb0e5ec/image.png)
Click it and hit `start`, then hit `Accessories`, then hit `Files`.
Now you can check the remote file folder from your local machine!
Also, you can open remote terminal etc.

**5. Disconnect**

 If you are disconnected, your session is still running on the remote server.   You may also disconnect by closing xpra or choosing "Disconnect" from the xpra X in the system tray.  If you are finished with your session, you can run "xpra stop" from the shell from your workstation, or use system tray X -> Server -> "Shutdown Server".
