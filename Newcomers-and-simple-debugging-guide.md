# Newcomers and simple debugging guide

**_Attention: This is not a complete guide for running your node, this is only a newcomers guide and simple debugging, for more information please visit https://github.com/Ben10Brasileiro/raspiblitz/wiki/Newcomers-and-simple-debugging-guide/_edit#support-plataforms_**

## Objective of why to DIY your node and donations to support the project
This guide is destined to newcomers and anyone who rans into a problem and doesn't know how to solve it.
The criteria for the items here are the frequent occurence of new Blitzers asking this things, the importance of them to learn basic Blitz and Linux commands.

If you have and issue, question, doubt, information, suggestion, check first the github FAQ, github Issues, the Telegram group, the FAQ telegram group, and search for key words of the problem you are having. Normally it will be solved by searching and testing. You will learn along the way. But, if none of the prented issues are related to you, then you can open send a message to the Telegram group. If none of the answers solve a problem, create New Issue on github, providing all the information you have about what happened. The best learning method to solve your problems, would be to DIY, which is the purpose of this Raspiblitz full-node, its DIY.

Raspiblitz is enhancing, open source, excellent project, it may have some bugs, but that´s because it´s new. Constant development, enhancing, and you also will get better by learning to manange your own node, learning linux, learning command lines.

You can optionally support the developers by donating via Lightning to pay a beer when Hackaton happens, paying costs of development, vpn, time: 
* Rootzoll: https://tallyco.in/s/r5lx23/
* Openoms: https://paynym.is/+youngsky71a

There are other ways of helpig the Raspiblitz project, you can test the Release Candidates of a new version to be implemented on your Pi (if you have a spare testing node preferably), check if everything is working, all the services, screen, commands.

## Support plataforms
If you ran into any issues, use this basic guide, search for related issues github, main Raspiblitz telegram groupd, RaspiblitzFAQ also on telegram and Raspiblitz tem on keybase. Important notice: our team is runned by volunteers, this means that no one have the obligation to respond to you at the exact time you ask, but we are very happy to help you if needed. If you have any doubt:

--> DIY research:
* Github: Search for related issues: https://github.com/rootzoll/raspiblitz/issues?q=is%3Aissue
* README Github: https://github.com/rootzoll/raspiblitz/blob/v1.6/README.md
* FAQ github: https://github.com/rootzoll/raspiblitz/blob/v1.6/FAQ.md
* FAQ telegram: https://t.me/RaspiBlitzFAQ
* Dive into the code that runs your node

--> Ask the community:
* Main Telegram: https://t.me/raspiblitz
* Keybase: https://keybase.io/team/raspiblitz


## Hardware problems:
Issues: not recognizing hdd/ssd, not mounted, taking too long to sync
https://github.com/rootzoll/raspiblitz#hardware-needed
It's important to buy the same brand and models, as other other models and brands may not work. 
These parts were chosen due to have passed multiple users testing, proving reliability.
If you don't have the hardware pieces to deliver to your region, try your best to find local vendors selling the same hardware especifications.

**Prefer this type of hardware (This is not all the hardware, just what you need to look for when buying one)**
* SSD 1TB with UASP and TRIM (it is no recommended to use less than 1TB)
* SSD connector with UASP and TRIM support (faster and reliable)
* UPS with usb power chute (safely shutdown the Blitz when there is power cut and you don't even have to move a finger)
* POWERSUPPLY 3.0 A (don't go cheap, on this, as it maintains all the energy to operate your node)
* HEATSINK (make you hardware cooler to avoid throttling and extending its life) (can use fan if you want, but it causes noise)


_Old hardware and chepear hardware could increase the likelyhood of something unwanted happening to your node, so avoid this:_
_HDD, not using the recommended drive case, cheap powersupply, no heatsink, no UPS, older model of Pi such as RPI3_


## Flash microSD card with the new image
When should you do this: When there is a new release, when you ran into a problem and no one could solve, when insctructed by the community in order to correct a failed image. Considerations: Do not build the sd card image yourself if you don't understand why to do this.
1. Downloading the image -> https://github.com/rootzoll/raspiblitz#downloading-the-software
1. Verify shasum and signature -> https://github.com/rootzoll/raspiblitz/blob/v1.6/FAQ.md#how-to-verify-the-sd-card-image-after-download
1. Flash the microSD card -> https://github.com/rootzoll/raspiblitz#write-the-sd-card-image-to-your-sd-card


## Update you Raspiblitz for a new realease
When should I do this: New releases comes with additional features, services, patches and bug fixes, update when you are confortable with the code that will be running in your machine. Auto update is not secure, all the Raspiblitz updates are made by you the user for security, don't trust us, verify.
https://github.com/rootzoll/raspiblitz/blob/v1.6/README.md#updating-raspiblitz-to-new-version
1. Menu > Update > Release (This will make a full backup of your lnd)
1. Wait 10 seconds after the is turned off (LCD screen will be white) to turn of the power and flash you microSD card with the new image.
1. Do as instructed above https://github.com/Ben10Brasileiro/raspiblitz/wiki/Newcomers-and-simple-debugging-guide/_edit#flash-microsd-card-with-the-new-image


## Hangs on boot , cannot start the Blitz (Screen remains black, white, i2c /dev entries driver)

General: I2C hanging on boot could be cause by the following:
* Power outage -> you really should consider using an UPS Battery Backup to avoid a power cut or surge damaging you precious own node. https://github.com/rootzoll/raspiblitz/blob/v1.6/FAQ.md#how-to-connect-a-ups-to-the-raspiblitz
* Improper shutdown -> Do not unplug the power cable if the pi is still on, if is the only method to turn it off, unplug the LAN cable first to avoid causing problems to services/daemons that involves internet comunication.
The cleanest and safest way to shut down is to run `off`, for reboot run `restart`.
* If still after flashing new image, hangs on boot, if you don't have any screen `Ctrl+D`, you could login with hdmi using `Alt+F2` (User: admin, Default Password: raspiblitz, this password will be later modified to be Password A, which you can choose).

Specific to screens:
* HDMI: Run `sudo nano /boot/config.txt` and uncomment `HDMI_SAFE=0`
* LCD: If the screen remains white, even after reflashing the sd card, and it has functioned on the past, can be a broken screen or an update of the drivers that made this. Contact the vendor and explain your issues.


## Enable WIFI
If you have the microSD card still plugged on your computer, drop a file named `wifi` on the /boot folder with the lines below.

If you already are running the Raspiblitz `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf` and add the lines below.
Info: change the country US to your own country ISO Alpha-2 code. Search the ISO code here https://www.iso.org/obp/ui#search
Watch this guide for more support: https://youtu.be/77BBQWg1n8w?t=398
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
network={
        scan_ssid=1
        ssid="wifiName"
        psk="password"
}
```

## BTC sync and LN scan
Lightning scan stays at 0.01% but Blockchain is syncing. Don't worry, lightning scan will only start when the bitcoin blockchain completes (100.00%)
If you think bitcoin blockchain is not syncing, you can check on `debug`
To check ammount of btc peers connected to you run `bitcoin-cli getconnectioncount`


## Sync time
It's not possible to measure exact time for you, it may vary due to attacks on the Tor Network, your internet speed, but time will be severly increased if you are using a HDD, RPI3, a bad usb to sata connector without UASP and TRIM support, outages/power cut and no UPS battery backup.
It will take less than a week running with Tor and stable internet and SSD drive and RPI4 (parts recommend on github and mentioned above)


## Debug
I ran into a problem and doesn know what is its, for better explanation run `debug`
If you can figure out yourself, will be a great improvement on learning linux and coding.
I don't know how to solve this, run `/home/admin/XXdebugLogs.sh | nc termbin.com 9999` and post the link on github or telegram group.


## Services
Suggestions: Install one by one, wait until 1 service is finished downloadind and idexing, so you don't overload the Pi.
* If you ran into a problem involving a service you can check running `debug`
* But if you want specific service debugging (change SERVICE with the specific service name shown below): `sudo systemctl status SERVICE`
* If service is down/inactive `sudo systemctl restart SERVICE`
* For the logs of a service run `sudo journalctl -u SERVICE -b --no-pager -n20`

--> Service Name Some services you can choose to connect, substitute for the SERVICE below:
bitcoind, lnd, nginx, litd, btcpayserver, electrs, mempool, thunnderhub... and much more.


## Debugging services / daemons / webpages not loading
--> Tip: if you change "restart" with "status", you will get the current status of and logs of the chosen service
* `sudo nginx -t` -> Chech nginx configuration file
* `sudo systemctl restart nginx` -> Restart nginx
* `sudo systemctl restart SERVICE` -> Restart defined server


## QR code stuck on LCD screen / doesn't fit / too big
* If the QR code doesn't disappear on the LCD screen run `sudo pkill fbi`
* Mac or Linux: `Ctrl-` to minimize and `Ctrl+` to maximize
* QR too big Windows: 
```
lndconnect -j > /var/cache/raspiblitz/mobileWallet.txt
qrencode -t ansiutf8 < /var/cache/raspiblitz/mobileWallet.txt
```

## Main Blitz commands
* `raspiblitz` or `blitz` -> When tip_synced=0 will be shown the scanning and syncing screen of bitcoin and lightning. When tip_synced=1 will have the same efect as the command menu below.
* `status` -> Show hardware, software, addresses, wallet information an status
* `menu` or `bash` -> Show menu
* `debug` -> Debug presenting all essential logs
* `restart` -> Reboot
* `off` -> Shutdown
* `lncli unlock` -> Unlock lightning wallet


## Linux commands
* `su -` -> Root user
* `su - admin` -> Bitcoin and Lightning user
* `pwd` -> Show the path to current directory
* `ls` -> List the files on the current directory
* `ls -a` -> Lis all the files on the current directory (Includes .hidden files)
* `sudo nano Example.txt` -> Edit with superuser privilege file
* `sudo find / -name "filename*"` -> Finds a file that matches the input