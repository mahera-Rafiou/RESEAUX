# Manuel utilisateur

* NOMS : Arthur Mabit et Mahera Rafiou
* GROUPE de TP : 4
* X : 180
* SECRET : betaceti betaccassiopeiae
* IP_CLIENT : 172.20.180.1
* IP_DHCP : 172.20.180.2
* IP_SMTP : 192.168.0.80
* IPs du ROUTEUR : 172.20.180.254 (vlan) et 192.168.0.180 (lan)



## Plan d'adressage

* **CLIENT** : `172.20.180.1/24` (Interface virtuelle : `vlan180` sur `eth2`) — Adresse MAC : `fa:f1:8f:9e:1a:fd`
* **DHCP** : `172.20.180.2/24` (Interface virtuelle : `vlan180` sur `eth2`)
* **ROUTEUR** :
  * Côté VLAN : `172.20.180.254/24` (Interface virtuelle : `vlan180` sur `eth2`)
  * Côté LAN : `192.168.0.180/24` (Interface physique : `eth3`)
* **DNS** : `192.168.0.254/24` (Interface physique : `eth3`)

> La configuration réseau (VMs, VLAN 180, routage) est décrite dans le `rapport1.md` et doit être réalisée au préalable.

## Commandes de configuration



## Partie 1 : Installation du service DHCP

### Dans DHCP

```bash
vm-run DHCP
apt install isc-dhcp-server
```


---

## Partie 2 : Configuration de l'interface d'écoute

### Dans DHCP

Ouvrir le fichier de configuration de l'interface :

```bash
nano /etc/default/isc-dhcp-server
```

Modifier la ligne `INTERFACESv4` :

```
INTERFACESv4="vlan180"
```

---

## Partie 3 : Récupération de l'adresse MAC du CLIENT

### Dans CLIENT

```bash
ip link show vlan180
```

> Donne l'adresse MAC. Dans notre cas : `fa:f1:8f:9e:1a:fd`

---

## Partie 4 : Configuration du fichier dhcpd.conf

### Dans DHCP

```bash
nano /etc/dhcp/dhcpd.conf
```

Ajouter le bloc suivant :

```
subnet 172.20.180.0 netmask 255.255.255.0 {
  range 172.20.180.10 172.20.180.100;
  option routers 172.20.180.254;
  option domain-name "betacetibetaccassiopeiae.org";
  option domain-name-servers 192.168.0.254;
  host machine-client {
    hardware ethernet fa:f1:8f:9e:1a:fd;
    fixed-address 172.20.180.1;
  }
}
```

### Redémarrage du service

```bash
systemctl restart isc-dhcp-server
systemctl status isc-dhcp-server
```

> Le service doit afficher `Active: active (running)`.

---

## Partie 5 : Vérification côté CLIENT

La configuration IP statique du rapport 1 doit être supprimée avant de tester le DHCP.

### Dans CLIENT

```bash
ip addr flush dev vlan180
dhclient vlan180
```

```bash
ip route
```

> La première ligne doit afficher : `default via 172.20.180.254 dev vlan180`

```bash
ip addr show vlan180
```


---

## Capture de Trames

### dhcp.pcapng :

Dans DHCP, installer tcpdump et lancer la capture :

```bash
apt-get install tcpdump
tcpdump -i vlan180 -w DHCP.pcap
```

Dans CLIENT, libérer puis renouveler le bail :

```bash
vm-run CLIENT
dhclient -r vlan180
dhclient vlan180
```

Arrêter la capture dans DHCP avec `Ctrl+C`, puis récupérer le fichier :

```bash
scp root@172.21.180.107:/root/DHCP.pcap /var/home/$USER/
```

---

## Génération des logs

### A faire pour CLIENT et DHCP :

```bash
scp log root@<ip_eth0_vm>:/root/
vm-run <vm>
chmod +x log
./log > <vm>.log
exit
scp root@<ip_eth0_vm>:/root/<vm>.log .
```

---
## Analyse capture de trames - DHCP

La capture `dhcp.pcapng` illustre un échange DHCP complet, dit **DORA** (Discover, Offer, Request, Acknowledge), précédé d'un Release.

**Trame 1 - DHCP Release :** émise par CLIENT (`172.20.180.1`) lors du `dhclient -r`. CLIENT notifie le serveur qu'il libère son bail.

**Trame 2 - DHCP Discover :** CLIENT, sans adresse IP valide (`0.0.0.0`), diffuse en broadcast (`255.255.255.255`, UDP port 67) pour solliciter une configuration réseau.

**Trame 3 - DHCP Offer :** le serveur (`172.20.180.2`) propose l'adresse `172.20.180.1` (correspondance avec l'adresse MAC `fa:f1:8f:9e:1a:fd`), accompagnée de la passerelle `172.20.180.254`, du DNS `192.168.0.254` et du domaine `betacetibetaccassiopeiae.org`.

**Trame 4 - DHCP Request :** CLIENT diffuse à nouveau en broadcast pour accepter formellement l'offre.

**Trame 5 - DHCP ACK :** le serveur confirme l'attribution. CLIENT applique la configuration reçue.

Les trames Discover et Request sont en broadcast car CLIENT ne possède pas encore d'adresse IP au moment de leur émission. On vérifie que l'adresse attribuée est `172.20.180.1` (réservation MAC) et non une adresse de la plage dynamique `172.20.180.10–100`.