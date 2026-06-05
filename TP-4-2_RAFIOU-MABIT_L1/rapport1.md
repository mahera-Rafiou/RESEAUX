# Configuration réseau

* NOMS : Arthur Mabit et Mahera Rafiou
* GROUPE de TP : 4
* X : 180
* SECRET : betaceti betaccassiopeiae
* IP_CLIENT : 172.20.180.1
* IP_DHCP : 172.20.180.2
* IP_SMTP : 192.168.0.80
* IPs du ROUTEUR : 172.20.180.254 (vlan) et 192.168.0.180 (lan)



## Plan d'adressage

* **CLIENT** : `172.20.180.1/24` (Interface virtuelle : `vlan180` sur `eth2`)
* **DHCP** : `172.20.180.2/24` (Interface virtuelle : `vlan180` sur `eth2`)
* **ROUTEUR** : 
  * Côté VLAN : `172.20.180.254/24` (Interface virtuelle : `vlan180` sur `eth2`)
  * Côté LAN : `192.168.0.180/24` (Interface physique : `eth3`)
* **SMTP** : `192.168.0.80/24` (Interface physique : `eth3`)
* **DNS** : `192.168.0.254/24` (Interface physique : `eth3`)

## Tables de routage

### Table de routage CLIENT
| **destination** | **iface** | **gw** |
|-----------------|-----------|--------|
| 172.20.180.0/24 | vlan180   | 0.0.0.0 |
| 0.0.0.0/0       | vlan180   | 172.20.180.254 |

### Table de routage ROUTEUR
| **destination** | **iface** | **gw** |
|-----------------|-----------|--------|
| 172.20.180.0/24 | vlan180   | 0.0.0.0 |
| 192.168.0.0/24  | eth3      | 0.0.0.0 |

### Table de routage SMTP
| **destination** | **iface** | **gw** |
|-----------------|-----------|--------|
| 192.168.0.0/24  | eth3      | 0.0.0.0 |
| 0.0.0.0/0       | eth3      | 192.168.0.180 |

## Commandes de configuration



## Partie 1 : Création des VMs et configuration VLAN 180

### Création des VMs

```bash
vm-add -d CLIENT
vm-add -d DHCP
vm-tp-add ro-dns-sae203
vm-add -d SMTP
vm-add -d ROUTEUR
```

### Dans CLIENT

```bash
vm-run CLIENT
ip link add link eth2 name vlan180 type vlan id 180
ip addr add 172.20.180.1/24 dev vlan180
ip link set eth2 up
ip link set vlan180 up
```

### Dans DHCP

```bash
vm-run DHCP
ip link add link eth2 name vlan180 type vlan id 180
ip addr add 172.20.180.2/24 dev vlan180
ip link set eth2 up
ip link set vlan180 up
```

### Dans ROUTEUR

```bash
vm-run ROUTEUR
ip link add link eth2 name vlan180 type vlan id 180
ip addr add 172.20.180.254/24 dev vlan180
ip link set eth2 up
ip link set vlan180 up
```

### Vérification

Depuis DHCP, pinger CLIENT :

```bash
ping 172.20.180.1  # CLIENT dans vlan180
```

> Les pongs reviennent, connexion OK.

---

## Partie 2 : Mise en place du LAN

### Dans ROUTEUR

```bash
ip addr add 192.168.0.180/24 dev eth3
ip link set eth3 up
```

### Dans SMTP

```bash
ip addr add 192.168.0.80/24 dev eth3
ip link set eth3 up
```

> Pour retrouver l'adresse SMTP : `host smtp180.mail180.com`

### Configuration DNS

Dans ROUTEUR :

```bash
echo "nameserver 192.168.0.254" > /etc/resolv.conf
```

Dans SMTP :

```bash
echo "nameserver 192.168.0.254" > /etc/resolv.conf
```

### Vérification

Depuis ROUTEUR :

```bash
ping 192.168.0.80   # SMTP marche
ping 192.168.0.254  # DNS marche (après vm-run ro-dns-sae203)
```

> Démarrer le DNS avec `vm-run ro-dns-sae203` si le ping vers le DNS échoue.

---

## Partie 3 : Routage inter-réseaux

### Dans ROUTEUR : activation du forwarding IP

```bash
sysctl -w net.ipv4.ip_forward=1
```

### Dans CLIENT : ajout passerelle et DNS

```bash
ip route add 192.168.0.0/24 via 172.20.180.254
echo "nameserver 192.168.0.254" > /etc/resolv.conf
```

### Dans DHCP : ajout passerelle

```bash
ip route add 192.168.0.0/24 via 172.20.180.254
```

### Dans SMTP : ajout passerelle et DNS

```bash
ip route add 172.20.180.0/24 via 192.168.0.180
echo "nameserver 192.168.0.254" > /etc/resolv.conf
```

### Vérification finale

Depuis SMTP :

```bash
ping 172.20.180.1  # CLIENT marche
ping 172.20.180.2  # DHCP marche
```

Depuis DHCP :

```bash
ping 192.168.0.80   # SMTP marche
ping 192.168.0.254  # DNS marche
```

Depuis CLIENT :

```bash
ping 192.168.0.180  # ROUTEUR côté LAN marche
ping 192.168.0.80   # SMTP marche
ping 192.168.0.254  # DNS marche
```

---
## Capture de Trames

#### vlan.pcapng:
```bash 
vm-tcpdump CLIENT eth2 #Sert à ouvrir wireshark 
```

```bash
vm-run CLIENT
ping -c 4 172.20.180.2 
```

### dns.pcapng:
```bash
vm-tcpdump CLIENT vlan180
```
```bash
host smtp180.mail180.com
```

### routage_1.pcapng et routage_2.pcapng:
```bash
vm-tcpdump ROUTEUR vlan180
```
```bash 
vm-tcpdump ROUTEUR eth3
```
```bash 
vm-run CLIENT
ping -c 4 192.168.0.80
```


---

## Génération des logs:

### A faire pour chaque vm (CLIENT, DHCP, SMTP et ROUTEUR):

```bash
scp log root@172.21.180.109:/root/
vm-run <vm>
chmod +x log
./log > <vm>.log
exit
scp root@172.21.180.109:/root/<vm>.log .
```