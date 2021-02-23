# Newcomers and simple debugging guide

**_Attention: This is not a complete guide for running your node. This is only a guide for newcomers and simple debugging. For more information please visit https://github.com/Ben10Brasileiro/raspiblitz/wiki/Newcomers-and-simple-debugging-guide/_edit#support-plataforms_**

## Objective of why to DIY your node and donations to support the project
This guide was created for newcomers and anyone who runs into a problem and doesn't know how to solve it.
The criteria for the items here are the frequent occurences of new Blitzers asking common questions, and the importance of them learning basic Blitz and Linux commands.

If you have an issue, question, doubt, information, suggestion, check first the github FAQ, github Issues, the Telegram group, the FAQ telegram group, and search for key words of the problem you are having. Normally, it will be solved by searching and testing. You will learn along the way. But, if none of the presented issues are related to your situation, then you can send a message to the Telegram group. If none of the answers solves a problem, create a New Issue on Github, providing all the information you have about what happened. The best learning method to solve your problems would be to DIY, which is the purpose of this Raspiblitz full-node. It is DIY.

Raspiblitz is an enhancing, open source, excellent project. It may have some bugs, but that´s because it´s new. Constant development, enhancing, and you also will get better by learning to manange your own node, learning linux, learning command line interface.

You can optionally support the developers by donating via Lightning to pay for a beer when Hackathon happens, paying costs of development, vpn, time: 
* Rootzoll: https://tallyco.in/s/r5lx23/
* Openoms: https://paynym.is/+youngsky71a

There are other ways of helping the Raspiblitz project, you can test the Release Candidates of a new version to be implemented on your Pi (if you have a spare testing node preferably). Check if everything is working, all the services, screen, commands.

## Support plataforms
If you run into any issues, use this basic guide, search for related issues on Github, the main Raspiblitz Telegram group, the RaspiblitzFAQ group, also on Telegram, and the Raspiblitz team on keybase. Important notice: Our team is run by volunteers. No one has the obligation to respond to you at the exact time you ask, but we are very happy to help you if needed. If you have any doubt:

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
Issues: not recognizing HDD/SSD, not mounted, taking too long to sync
https://github.com/rootzoll/raspiblitz#hardware-needed
It's important to buy the same brand and models as described, as other other models and brands may not work.
These parts were chosen due to having passed multiple users testing, proving reliability.
If you can't have the hardware pieces delivered to your region, try your best to find local vendors selling the same hardware specifications.

**Prefer this type of hardware (This is not all the hardware, just what you need to look for when buying)**
* SSD 1TB with UASP and TRIM (it is no recommended to use less than 1TB)
* SSD connector with UASP and TRIM support (faster and reliable)
* UPS with USB power chute (safely shutdown the Blitz when there is power cut and you don't even have to move a finger)
* POWERSUPPLY 3.0 A (don't go cheap on this, as it maintains all the energy to operate your node)
* HEATSINK (keeps your hardware cooler to avoid throttling, and extends its life) (You can use a fan if you want, but it causes noise)


_Older and chepear hardware can increase the likelihood of something unwanted happening to your node, so avoid these:_
_HDD, not using the recommended drive case, cheap powersupply, no heatsink, no UPS, older model of Pi such as RPI3_


## Flash your microSD card with the new image
When should you do this: When there is a new release, when you run into a problem that no one can solve, when insctructed by the community in order to correct a failed image. Considerations: Do not build the SD card image yourself if you don't understand how to do this.

1. Downloading the image -> https://github.com/rootzoll/raspiblitz#downloading-the-software
1. Verify shasum and signature -> https://github.com/rootzoll/raspiblitz/blob/v1.6/FAQ.md#how-to-verify-the-sd-card-image-after-download
1. Flash the microSD card -> https://github.com/rootzoll/raspiblitz#write-the-sd-card-image-to-your-sd-card


## Update you Raspiblitz for a new realease
When should I do this: New releases comes with additional features, services, patches and bug fixes. Update when you are comfortable with the code that will be running in your machine. Auto update is not secure, all the Raspiblitz updates are made by the users for security, don't trust us, verify.

https://github.com/rootzoll/raspiblitz/blob/v1.6/README.md#updating-raspiblitz-to-new-version
1. Menu > Update > Release (This will make a full backup of your lnd)
1. Wait 10 seconds after the node is stopped (LCD screen will be white) to turn off the power, and flash your microSD card with the new image.
1. Do as instructed above https://github.com/Ben10Brasileiro/raspiblitz/wiki/Newcomers-and-simple-debugging-guide#flash-microsd-card-with-the-new-image


## Hangs on boot , cannot start the Blitz (Screen remains black, white, i2c /dev entries driver)

**General: I2C hanging on boot could be caused by the following:**
* Power outage -> you really should consider using an UPS Battery Backup to avoid a power cut or surge that can damage your precious node. https://github.com/rootzoll/raspiblitz/blob/v1.6/FAQ.md#how-to-connect-a-ups-to-the-raspiblitz
* Improper shutdown -> Do not unplug the power cable if the pi is still on. If it is the only method to turn it off, unplug the LAN cable first to avoid causing problems to services/daemons that involve internet comunication.
The cleanest and safest way to shut down is to run `off`, for reboot run `restart`.

DISCLAIMER about the topic Best solution below: It is a hardware issue having to handle a lot of services at unexpected shutdown or software related to the RaspiOS, the recommentations above still stand as good measure to protect you Pi, but there is no garantee it won't stop at boot for (still under test).

**Best solution:**
* UPS battery backup with power chute port to safely shut off the Raspi without user interaction. APC UPS, 600VA UPS Battery Backup & Surge Protector, BE600M1 Backup Battery Power Supply, USB Charger, Back-UPS Series Uninterruptible Power Supply: (https://www.amazon.com/APC-Battery-Protector-Back-UPS-BE600M1/dp/B01FWAZEIU?ref_=ast_sto_dp&th=1)
* Good performance microSD card. Samsung PRO Endurance 32GB 100MB/s (U1) MicroSDXC Memory Card with Adapter (MB-MJ32GA/AM)(https://www.amazon.com/dp/B07B98GXQT/ref=twister_B08DGBGKCJ?_encoding=UTF8&psc=1)

**Quick login:**
* If, after flashing the new image it still hangs on boot, and if you don't have any screen `Ctrl+D`, you could login with hdmi using `Alt+F2` (User: admin, Default Password: raspiblitz, this password will be later modified to be Password A, which you can choose).

Correct problems on specific to screens:
* HDMI: Run `sudo nano /boot/config.txt` and uncomment `HDMI_SAFE=0`
* LCD: If the screen remains white even after reflashing the sd card and the Pi is _powered on_, and it has functioned in the past, it could be caused by a broken screen or an update of the drivers. Contact the vendor and explain your issues.


## Enable WIFI
If you have the microSD card still plugged on your computer, drop a file named `wifi` on the /boot folder with the lines below.

If you already are running the Raspiblitz do: `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf` and add the lines below.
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
Lightning scan stays at 0.01% but the Blockchain is syncing. Don't worry, lightning scan will only start when the bitcoin blockchain completes (100.00%)
If you think the bitcoin blockchain is not syncing, you can check on `debug`
To check how many btc peers are connected to your node run `bitcoin-cli getconnectioncount`


## Sync time
It's not possible to measure exact time for you. It may vary due to attacks on the Tor Network, or your internet speed, but the time needed will be significantly increased if you are using an HDD, RPI3, a bad USB to SATA connector without UASP and TRIM support, or outages/power cuts and no UPS battery backup.
It will take less than a week running with Tor and a stable internet and SSD drive and RPI4 (using parts recommend on github and mentioned above)


## Debug
If you run into a problem and don't know what it is, for a better explanation run `debug`.
If you can figure out yourself, will be a great improvement to your learning linux and coding.
If you don't know how to solve the problem, run `/home/admin/XXdebugLogs.sh | nc termbin.com 9999` and post the link on Github or the Main Telegram group.


## Services
Suggestions: Install one at a time and wait until each service is finished downloading and indexing, so you don't overload the Pi.
* If you run into a problem involving a service you can check by running `debug`
* If you want specific service debugging (change SERVICE with the specific service name shown below): `sudo systemctl status SERVICE`
* If the service is down/inactive `sudo systemctl restart SERVICE`
* For the logs of a service run `sudo journalctl -u SERVICE -b --no-pager -n20`

--> Service Name: Some services you can choose to connect, substitute for the SERVICE below:
bitcoind, lnd, nginx, litd, btcpayserver, electrs, mempool, thunnderhub... and much more.


## Debugging services / daemons / webpages not loading
--> Tip: if you change "restart" with "status", you will get the current status of and logs of the chosen service
* `sudo nginx -t` -> Check nginx configuration file
* `sudo systemctl restart nginx` -> Restart nginx
* `sudo systemctl restart SERVICE` -> Restart defined server


## QR code stuck on LCD screen / doesn't fit / too big
* If the QR code doesn't disappear on the LCD screen run `sudo pkill fbi`
* Mac or Linux: `Ctrl-` to minimize and `Ctrl+` to maximize
* QR is too big on Windows:
  
```
lndconnect -j > /var/cache/raspiblitz/mobileWallet.txt
qrencode -t ansiutf8 < /var/cache/raspiblitz/mobileWallet.txt
```

## Main Blitz commands
* `raspiblitz` or `blitz` -> When tip_synced=0 will be shown the scanning and syncing screen of bitcoin and lightning. When tip_synced=1 will have the same efect as the command menu below.
* `status` -> Show hardware, software, addresses, wallet information and status
* `menu` or `bash` -> Show menu
* `debug` -> Debug, presenting all essential logs
* `restart` -> Reboot
* `off` -> Shutdown
* `lncli unlock` -> Unlock lightning wallet


## Linux commands
* `su -` -> Root user
* `su - admin` -> Bitcoin and Lightning user
* `pwd` -> Show the path to current directory
* `ls` -> List the files on the current directory
* `ls -a` -> List all the files on the current directory (Includes .hidden files)
* `sudo nano Example.txt` -> Edit file with superuser privileges.
* `sudo find / -name "filename*"` -> Finds a file that matches the input.