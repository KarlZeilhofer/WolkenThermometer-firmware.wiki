Welcome to the WolkenThermometer-firmware wiki!


### Debug outputs for Wifi-Config mode (1-3s button pressed)
```
Project: WolkenThermometer V1.0

WifiConfig_run()
Turn WiFi on! - No debug over Serial any more!

AT+RST
got 'ready' after RST in src/wt-wifi.ino:97
AT+CWMODE=3
got 'no change' for CWMODE in src/wt-wifi.ino:116
AT+RST
got 'ready' after RST in src/wt-wifi.ino:138
AT+CWSAP="WT_ID_1","",1,0
got 'OK' for CWSAP in src/wt-wifi.ino:156
AT+CIPMUX=1
got 'OK' for CIPMUX in src/wt-wifi.ino:179
AT+CIPSERVER=1,8785
got 'OK' CIPSERVER in src/wt-wifi.ino:202
AT+CIPSTART=1,"UDP","192.168.4.255",8784
got 'OK' for CIPSTART in src/wt-wifi.ino:225
Waiting for incoming TCP connectionStarting do-while-loop
Still no packet received...
Still no packet received...
Still no packet received...
Still no packet received...
Still no packet received...
```