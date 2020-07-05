# Synchronisation des Linuxclients

Sobald ein Linuxclient synchronisiert wird, werden folgende Änderungen im Linuxclient vorgenommen

- es wird "update-grub" in einer chroot-Umgebung innerhalb des Linuxclients vorgenommen
- es wird der Hostname auf den korrekten Wert in ``/etc/hostname`` im Client gesetzt
- es werden die ssh-Zertifikate der Datei ``/root/.ssh/authorized_keys`` aus LINBO in die Client-Umgebung kopiert.
- es wird die Root-Partition in der Datei ``/etc/fstab`` im Linuxclient korrekt gepatched
- es wird die Opsi-Konfiguration im Client möglich gemacht
- es wird der Postsync-Mechanismus gestartet
- die Bootparameter und der Bootvorgang wird konfiguriert
- es werden die Labels aller Partitionen korrigiert