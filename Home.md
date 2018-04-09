How to Install:
```
apt-get install ddclient
sudo nano /etc/ddclient
```
Insert the following
```
############
# ddclient.conf
# namecheap
############
## update time in seconds, i believe
daemon=300
## you can open this file with any text editor to see what is being sent
cache=/tmp/ddclient.cache
pid=/var/run/ddclient.pid
## This line will get your public IP address if you're system is not directly connected
## to the internet, such as behind a firewall/router
use=web, web=dynamicdns.park-your-domain.com/getip
protocol=namecheap
server=dynamicdns.park-your-domain.com
## Your Domain name
login=dwim.space
password='XXXXXXXXXXXXXX'
ssl=yes
## this was the tricky part for me to figure out
## I was embarrassed with myself when I learned how easy it was
## separate each sub-domain you want to update with the IP address with a comma then space
c4neza
```
To start the service::
```
sudo update-rc.d ddclient defaults
sudo update-rc.d ddclient enable
systemctl start ddclient.service
```
To check status
```
systemctl status ddclient.service
```
Update
```
https://dynamicdns.park-your-domain.com/update?host=c4neza&domain=dwim.space&password=XXXXXXX&ip=187.217.96.44
```