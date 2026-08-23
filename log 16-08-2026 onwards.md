16-08-2026

\#setup static ip

found the range of wifi using wifi webpage provided by provider.

changed it to fit my needs the set up a static address by changing /etc/network/interfaces in nano from iface eno1 inet dhcp to address netmask gateway dns-nameserver

\# set up pihole

i first tried to install curl on the laptop turns out internet does not work and ping do not return. after some searching found out that i needed to install resolvconf to

make it so that the the dns-namespace forward the request. after returning to dhcp and install resolvconf setup static ip and installed pi hole.

afer going with default settings for pihole and clicking a picture of password. login to pihole dashboard and some blocklist found out i need to run sudo pihole -g to have lists download.

then find no traffic deverted to pihole after some back and forth and claude search figured out should restart pihole and wifi. It works but it does not work on jio setup box

as it seems to have no manuall setting and revert back to defalt dns after some logs on a brief on pihole.

problems: curl not installing: install resolvconf and setup static ip again.

&#x09;: pihole not work : restart pihole and wifi

&#x09;: blocklist not downloading: sudo pihole -g

used pihole disable at end

to start again will use pihole enable

to check pihole status use : sudo systemctl status pihole



23-08-2026

leaving the pi hole project here later will try to make a one click pi hole installer.

