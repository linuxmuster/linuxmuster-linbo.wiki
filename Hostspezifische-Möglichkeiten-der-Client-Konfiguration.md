Die hostspezifischen Konfigurationsmöglichkeiten sind ab [linuxmuster-linbo 2.3.26](https://github.com/linuxmuster/linuxmuster-linbo/tree/2.3.26) verfügbar.

# Host spezifische DHCP-Optionen

## Konfiguration

In der Workstationsdatei _/etc/linuxmuster/workstations_ können für jeden Host im achten Feld spezifische DHCP-Optionen angegeben werden. Mehrere Optionen werden mit Komma getrennt und Anführungszeichen müssen mit einem Backslash maskiert werden. Beispiel einer Hostzeile:  

``r100;r100-pc01;xenial916;00:0C:29:11:11:11;10.16.100.1;;;filename \"pxelinux.0\",next-server 10.16.1.5;1;1;1``

Im Beispiel werden beim Workstationimport für den Host _r100-pc01_ die zusätzlichen DHCP-Optionen  

``filename "pxelinux.0";``  
``next-server 10.16.1.5;``  

in _/etc/dhcp/dhcpd.conf.linuxmuster_ automatisch eingetragen:  

``host 10.16.100.1 {``  
``  hardware ethernet 00:0C:29:11:11:11;``  
``  fixed-address 10.16.100.1;``  
``  option host-name "r100-pc01";``  
``  option extensions-path "xenial916";``  
``  filename "pxelinux.0";``  
``  next-server 10.16.1.5;``  
``}``  

Diese Möglichkeit der hostspezifischen Konfiguration ist zum Beispiel bei Terminalserver-Clients nützlich um abweichende Bootimages und Serveradressen zu konfigurieren.

## Alternative Bootimages für BIOS-Clients

Für Legacy-BIOS-Hardware (nicht UEFI) mit Problemen beim Netzwerkboot kann ein alternatives schlankeres Grub-Bootimage zugewiesen werden. Der Eintrag  

``filename \"boot/grub/i386-pc/core.min\"``  

im achten Feld der Hostzeile erledigt das beim Workstationsimport.

## Abweichungen bei linuxmuster.net 7

- Die Standard-Workstationsdatei befindet sich unter _/etc/linuxmuster/sophomorix/default-school/devices.csv_.  

- Anführungszeichen in der Workstationsdatei werden nicht maskiert. Beispiel:  
  ``r100;r100-pc01;xenial916;00:0C:29:11:11:11;10.16.100.1;;;filename "pxelinux.0",next-server 10.16.1.5;1;1;1``  

- Der Befehl zum Workstationsimport lautet ``linuxmuster-import-devices.py``.  

- Die entsprechende DHCP-Konfigurationsdatei ist _/etc/dhcp/devices.conf_.  
