Login in with the default credentials
Type nmtui into the command line
* click edit the connection
* choose your device name
* > **Quick note: use the tab key and the up and down arrows to move around nmtui.**
* Change the IPv4 configuration from automatic to manual
* Show the IPv4 configuration
* Write down your IP Address, Gateway, DNS servers, and Search Domains in the appropriate spots.
* > **Quick note for your IP address: there is no option to put down the netmask but you do have to write it down. Simply write it down right after your IP Address.** 
* >> Example: x.x.x.x/24
* > **You can leave your Search Domain blank if you don't have any.**
* Make sure automatically connect **is** marked with the X.
* Hit okay and then hit back. 
* At this moment you can set your hostname for the system. Do this by clicking Set system hostname in the main menu.
* Exit nmtui

***

At this point you can type on the command line ifconfig to see your IP Address there. However sometimes when you do that for the first time after configuring your system it wont be there. 
* Fix this by typing in the command line: systemctl restart network
* Then simply issue the ifconfig command and you should be good to go!
* > Don't worry if your new hostname doesn't show up immediately either. Type exit and that should be fixed as well.

***

Login to root again but now we're going to add a new user.
Type useradd and then your username
* Example: useradd korra

User korra needs a password!

* Type in the command line: passwd korra
* Then give korra whatever password they want.

Let's give korra admin privileges by typing in the command line: 
* usermod -aG wheel korra
