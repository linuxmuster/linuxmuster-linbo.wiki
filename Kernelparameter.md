# LINBO-Kernelparameter
werden in die start.conf-Datei der Rechnergruppe eingetragen:  
`KernelOptions = quiet splash`  
Der Workstationsimport trägt die Parameter in die PXE-Boot-Konfiguration der Rechnergruppe ein.

## forcegrub
Erzwingt bei Bootproblemen auf EFI-Systemen den Boot über Grub.

## quiet
Unterdrückt Kernel-Bootmeldungen.

## splash
Zeigt grafische Splashscreen beim Bootvorgang. Ohne diesen Parameter wird beim Booten nur Text auf der Konsole ausgegeben.
