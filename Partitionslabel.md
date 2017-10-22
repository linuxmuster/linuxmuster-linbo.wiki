# Die Verwendung von Partitionslabel mit linuxmuster-linbo

linuxmuster-linbo unterstützt Partitionslabel seit [Version 2.3.0](https://github.com/linuxmuster/linuxmuster-linbo/tree/2.3.0-3). Allerdings werden sie erst mit [Version 2.3.29](https://github.com/linuxmuster/linuxmuster-linbo/tree/2.3.29) zum Mounten von Dateisystemen genutzt. Zuvor war die Nutzung auf Postsyncskripte beschränkt.

## Definition von Partitionslabeln in der start.conf-Datei

Ein Partitionslabel wird in einer Partition-Section mit dem Key-Wort _Label_ definiert:

`[Partition]`  
`Dev = /dev/sda3`  
`Label = win10`  
`Size = 50G`  
`Id = 7`  
`FSType = ntfs`  
`Bootable = yes`  

Vollständige Beispieldatei siehe [start.conf-win10-ubuntu-efi](https://raw.githubusercontent.com/linuxmuster/linuxmuster-linbo/master/files/common/var/linbo/examples/start.conf.win10-ubuntu-efi).

## Anwenden von Partitionslabeln

Sind in der start.conf-Datei Partitionslabel definiert, werden diese beim Formatieren einer Partition mit **Linbo** automatisch gesetzt. Danach verwendet **Linbo** beim Mounten eines Dateisystems den Label unabhängig davon unter welchem Device-Pfad die Partition aktuell zu finden ist. So wird eine Partition immer gefunden, auch wenn sie zum Beispiel wegen eines eingesteckten USB-Sticks einen anderen Device-Pfad hat (z. Bsp. `/dev/sdb1` statt `/dev/sda1`).

Nachträglich können Partitionslabel mit dem neuen **linbo-remote**-Befehl _label_ gesetzt werden:  
`linbo-remote [-c|-p] label [-i <hostname>|-g <group>|-r <room>]`  

**Wichtig:**  
Zum Zeitpunkt des Setzens eines Partitionslabels müssen die Partitionen des Clients genau unter dem Device-Pfad zu finden sein, wie er in der start.conf-Datei der jeweiligen Gruppe definiert ist.
