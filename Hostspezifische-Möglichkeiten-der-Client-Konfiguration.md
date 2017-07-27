Die hostspezifischen Konfigurationsmöglichkeiten sind ab [linuxmuster-linbo 2.3.26](https://github.com/linuxmuster/linuxmuster-linbo/tree/2.3.26) verfügbar.

# Host spezifische DHCP-Optionen

In der Workstationsdatei _/etc/linuxmuster/workstations_ können für jeden Host im achten Feld spezifische DHCP-Optionen angegeben werden. Mehrere Optionen werden mit Komma getrennt, Anführungszeichen müssen mit einem Backslash maskiert werden und abschließendes Semikolon wird weggelassen. Beispiel einer Hostzeile: 
<code>
r100;r100-pc01;xenial916;00:0C:29:11:11:11;10.16.100.1;;;filename \"pxelinux.0\",next-server 10.16.1.5;1;1;1
</code>
Im Beispiel werden beim Workstationimport für den Host r100-pc01 die zusätzlichen DHCP-Optionen
<code>
filename "pxelinux.0"
next-server 10.16.1.5
</code>
in ///etc/dhcp/dhcpd.conf.linuxmuster// eingetragen:
<code>
host 10.16.100.1 {
  hardware ethernet 00:0C:29:11:11:11;
  fixed-address 10.16.100.1;
  option host-name "r100-pc01";
  option extensions-path "xenial916";
  filename "pxelinux.0";
  next-server 10.16.1.5;
}
</code>

Die oben dokumentierten Optionen können zum Beispiel bei Terminalserver-Clients Verwendung finden um abweichende Bootimages und Serveradressen zu konfigurieren.

Hardware((bestimmte Realtek-Onboard-NICs und Xen-Clients)) mit Problemen beim Netzwerkboot kann ein schlankeres Grub-Bootimage zugewiesen werden. Der Eintrag
<code>
filename \"boot/grub/i386-pc/core.min\"
</code>
im achten Feld der Hostzeile erledigt das beim Workstationsimport.