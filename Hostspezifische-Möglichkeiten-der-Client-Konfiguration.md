Die hostspezifischen Konfigurationsmöglichkeiten sind ab [linuxmuster-linbo 2.3.26](https://github.com/linuxmuster/linuxmuster-linbo/tree/2.3.26) verfügbar.  

**Wichtig**: Nach dem Upgrade auf 2.3.26 muss ein **Workstationsimport** durchgeführt werden.

# Hostspezifische DHCP-Optionen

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

## Alternative PXE-Bootimages für BIOS-Clients

Für Legacy-BIOS-Hardware (nicht UEFI) mit Problemen beim Netzwerkboot kann ein alternatives schlankeres Grub-Bootimage zugewiesen werden. Der Eintrag  

``filename \"boot/grub/i386-pc/core.min\"``  

im achten Feld der Hostzeile erledigt das beim Workstationsimport.

## Abweichungen in linuxmuster.net 7

- Die Standard-Workstationsdatei befindet sich unter _/etc/linuxmuster/sophomorix/default-school/devices.csv_.  

- Anführungszeichen in der Workstationsdatei werden nicht maskiert. Beispiel:  
  ``r100;r100-pc01;xenial916;00:0C:29:11:11:11;10.16.100.1;;;filename "pxelinux.0",next-server 10.16.1.5;1;1;1``  

- Der Befehl zum Workstationsimport lautet ``linuxmuster-import-devices.py``.  

- Die entsprechende DHCP-Konfigurationsdatei ist _/etc/dhcp/devices.conf_.  

# Hostspezifische PXE-Konfiguration

Unter _/var/linbo/boot/grub/hostcfg_ wird beim Workstationsimport für jeden Host ein Link zur jeweiligen Gruppenkonfigurationsdatei angelegt:  

``r100-pc01.cfg -> ../xenial916.cfg``  
``r100-pc02.cfg -> ../xenial916.cfg``  
``r100-pc03.cfg -> ../win7.cfg``  
``r100-pc04.cfg -> ../win7.cfg``  

Das ermöglicht Clients, die beim Netzwerkboot die DHCP-Option _extensions-path_ nicht auswerten können (z. Bsp. Xen-Clients), trotzdem ihre Gruppenkonfiguration anhand ihres Hostnamens, der zu diesem Bootzeitpunkt bekannt ist, herunterzuladen.

Eine weitere Möglichkeit der hostspezifischen Konfiguration bietet sich, indem statt des Links eine angepasste Datei _[hostname].cfg_ abgelegt wird. Diese Datei wird dann beim Workstationsimport nicht verändert.

## Abweichungen in linuxmuster.net 7

Die hostspezifischen Konfigurationsdateien liegen unter _/srv/linbo/boot/grub/hostcfg_.

# Hostspezifische PXE-Bootimages

Dies ist eine weitere Möglichkeit Hardware, die beim Netzwerkboot mit Grub scheitert, in den Griff zu bekommen. Hostspezifische Bootimages enthalten eine spezielle Konfigurationsdatei, die alle relevanten Netzwerkparameter (Interfacename, eigene IP, Server-IP, MAC-Adresse etc.) zur Verfügung stellt, wenn der grubeigene Treiber die Netzwerkhardware nicht entsprechend initialisieren konnte.  

## Erzeugung

Die Erzeugung eines hostspezifischen Bootimages erfolgt mit dem Skript  
``/usr/share/linuxmuster-linbo/mkgrubhostimg.sh``, das folgende Optionen bietet:

Option          | Bedeutung
----------------|------------------------------------------------------------------------------------------------
``-n [hostname]`` | übergibt den Hostnamen
``-s``            | Trägt die notwendigen DHCP-Optionen in die Workstationsdatei und in die DHCP-Konfiguration ein.
