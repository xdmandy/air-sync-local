# Accessing Internet when AIR SYNC imaged is flashed

To start internet you have to unblock on board wifi (if your planning to use on board wifi present on raspberry pi
> NOTE:- If you are not connecting 8812au cards then onboard wifi will be named as wlan0, in that case edit `/etc/dhcpcd.conf` and comment out line `denyinterface wlan0` to connect to internet after internet need is done undo all the changes including this one. 

## Following steps unblocks on-board wifi ➖

Go to file present in `/etc/modprobe.d/blacklist-rtl88xxau` and uncommnet the line `blacklist brcmfmac` and
```bash
sudo reboot
```


## To connect to a router we can edit wpa_supplicant as follows :-

```bash
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
here edit the file as following
```bash
network={
	ssid=”yourwifiname”
	psk=”password”
}
```
After editing to connect to wifi network run following commands
```bash
sudo ip link set “wifi card name in ifconfig” up
sudo wpa_supplicant -B -i “wificard name” -c /etc/wpa_supplicant/wpa_supplicant.conf
sudo dhcpcd “wificard name”
```
After running last command you should be connected to your wifi network and should be get a ip address

`ping google.com` to confirm


## Lastly to start forwarding of network in wfb-ng run following commands :-

### On gs:-
```bash
sudo iptables -F
sudo iptables -X
sudo iptables -t nat -F
sudo iptables -t nat -X
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -I POSTROUTING -s 10.5.0.0/24 -j MASQUERADE
```
### On drone :-

sudo nano `/etc/wifibroadcast.cfg` In this file add these lines

```bash
[drone_tunnel]
fwmark = 30  #  traffic shaper label
ifname = 'drone-wfb'
ifaddr = '10.5.0.2/24'
default_route = True 
```

>NOTE: CONFIGURATION CHANGES IF FORWARDING IS TO BE DONE FROM DRONE TO GS AND VICE VERSA
## To check if everything is working ➖

``` bash
sudo iptables -t nat -L -v 
```
This should show forwarding to 10.5.0.0/24 `sudo sysctl net.ipv4.ip_forward`,this should be = 1

After these, the internet and ip forwarding should be working.
If your using wfb-ng to check which wificard/wlan is onboard one 
Run iwconfig the card with txpower=31dBm is on board wifi card.

Made by Mandar
