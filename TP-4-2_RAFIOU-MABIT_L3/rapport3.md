# Analyse session SMTP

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
* **SMTP** : `192.168.0.80/24` (Interface physique : `eth3`)
* **ROUTEUR** :
  * Côté VLAN : `172.20.180.254/24` (Interface virtuelle : `vlan180` sur `eth2`)
  * Côté LAN : `192.168.0.180/24` (Interface physique : `eth3`)
* **DNS** : `192.168.0.254/24` (Interface physique : `eth3`)

> La configuration réseau (VMs, VLAN 180, routage) est décrite dans le `rapport1.md`, et la configuration DHCP dans le `rapport2.md`. Ces deux étapes doivent être réalisées au préalable.

## Commandes de configuration



## Partie 1 : Installation du service SMTP (Postfix)

### Dans SMTP

```bash
vm-run SMTP
apt-get update
apt-get install postfix
```

Lors de l'installation, renseigner les options de configuration comme suit :

| Paramètre | Valeur |
|---|---|
| Type de configuration | `Site internet` |
| Nom du courrier système | `mail180.com` |
| Domaines acceptés | `mail180.com, localhost.localdomain, localhost` |
| Réseaux autorisés | `127.0.0.0/8, 192.168.0.0/24, 172.20.180.0/24` |
| Protocoles Internet | `IPv4 uniquement` |

> Les autres options sont laissées aux valeurs par défaut.

### Vérification

```bash
systemctl status postfix
```

> Le service doit afficher `Active: active (running)`.

---

## Partie 2 : Création d'un utilisateur de test

### Dans SMTP

```bash
adduser test
```

> Utiliser `test0` comme mot de passe. Laisser les autres champs vides.

---

## Partie 3 : Envoi d'un mail depuis CLIENT

### Capture de trames

Depuis le terminal de la machine hôte, lancer la capture :

```bash
vm-tcpdump CLIENT vlan180 -w smtp.pcapng
```

### Dans CLIENT

Ouvrir un second terminal et se connecter au serveur SMTP sur le port 25 :

```bash
vm-run CLIENT
nc smtp180.mail180.com 25
```

Saisir ensuite la session SMTP suivante :

```
ehlo client180
mail from: bob@betacetibetaccassiopeiae.org
rcpt to: test@mail180.com
data
MABIT, RAFIOU, betaceti betaccassiopeiae, 180
.
quit
```

---

## Analyse capture de trames - SMTP

La capture `smtp.pcapng` illustre une session SMTP complète entre CLIENT (`172.20.180.1`) et le serveur Postfix (`192.168.0.80`), acheminée via le ROUTEUR.

**Trames 1-2 — Résolution DNS :** CLIENT interroge le serveur DNS (`192.168.0.254`) pour résoudre `smtp180.mail180.com`. Le DNS répond avec l'adresse `192.168.0.80`.

**Trames 3-5 — Établissement TCP :** échange SYN / SYN-ACK / ACK entre CLIENT (`172.20.180.1`) et SMTP (`192.168.0.80`) sur le port 25. La connexion TCP est établie avant tout échange applicatif.

**Trame 6 — Bannière SMTP 220 :** le serveur annonce qu'il est prêt (`220 mail180.com ESMTP Postfix`).

**Trame 7 — EHLO :** CLIENT s'identifie (`ehlo client180`). Le serveur répond `250` en listant les extensions SMTP supportées.

**Trame 8 — MAIL FROM :** CLIENT déclare l'expéditeur (`bob@betacetibetaccassiopeiae.org`). Le serveur accepte avec `250 2.1.0 Ok`.

**Trame 9 — RCPT TO :** CLIENT désigne le destinataire (`test@mail180.com`). Le serveur vérifie que l'utilisateur existe localement et accepte avec `250 2.1.5 Ok`.

**Trame 10 — DATA :** CLIENT annonce l'envoi du corps du message. Le serveur répond `354` pour inviter CLIENT à transmettre le contenu.

**Trame 11 — Corps du mail :** CLIENT envoie la ligne `MABIT, RAFIOU, betaceti betaccassiopeiae, 180`, puis un point seul `.` sur une ligne pour clore le message. Le serveur confirme la remise avec `250 2.0.0 Ok`.

**Trame 12 — QUIT :** CLIENT demande la fermeture de la session. Le serveur répond `221`, puis la connexion TCP est fermée par un échange FIN / ACK.