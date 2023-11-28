```
#!/bin/bash
	
nameserver = $(cat /etc/resolv.conf | grep nameserver | awk '{print $2}')
xhost + $(nameserver)

if [ $# -lt 1 ]
then
	echo "Usage: ./start_sniffer.sh <channel> [HT20|HT40+|HT40-|80MHz] [capfile]"
else
	ch=$1
	if [ $# -gt 1 ]
	then
		bw=$2
	else
		bw=HT20
	fi

	sudo rfkill unblock wifi

	sudo ifconfig wlan0 down

	sudo iwconfig  wlan0 mode monitor

	sudo ifconfig wlan0 up
	
	sudo iw dev wlan0 set channel $ch $bw

	if [ $# -eq 3 ]
	then
		sudo /usr/bin/tcpdump -i wlan0 -w $3
	else
		sudo /usr/bin/wireshark -i wlan0
	fi

fi
```

```
[15:40] Felix Shi
sudo cp .Xauthority /root/

sudo ./Test/start_sniffer.sh  1
```