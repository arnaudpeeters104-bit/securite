# TP2 — Fiche de surface d'attaque d'ACME

Nom / identifiant : Arnaud Peeters — HE202508
Date : 03/12/2026
Position d'observation : Kali, hôte des deux réseaux Docker du labo (`172.21.0.0/24`, `172.22.0.0/24`).

## Carte observée

| IP | Ports et protocoles testés | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|
| `172.21.0.10` | `80/tcp` (top 1000 TCP + `-sV -sC`) | Apache httpd `2.4.69` | Top 1000 TCP seul, UDP non scanné |
| `172.21.0.11` | `22/tcp` (top 1000 TCP + `-sV -sC`) | OpenSSH `8.9p1 Ubuntu 3ubuntu0.18` | Version ≠ faille ; méthodes d'auth à vérifier |
| `172.21.0.13` | `6379/tcp` (`-sV -p6379`, `--script redis-info`) | Redis `7.4.11` (hors top 1000) | Auth requise ? commandes autorisées ? |
| `172.21.0.14` | Top 1000 TCP (`-sn`, `-sV`) | Aucun port ouvert détecté (ping OK) | Ports >1000 et UDP non testés |
| `172.22.0.12` | `3306/tcp` (top 1000 TCP + `-sV`) | MySQL `8.0.43` | Auth requise ; accès anonyme non prouvé |
| `172.22.0.13` | `139/tcp, 445/tcp` (top 1000 TCP + `-sV`) | Samba `smbd 4` | Partages et droits à énumérer (`smbclient`) |
| `172.22.0.14` | `161/udp` (`-sU -sV -p161`) | SNMPv2c (`snmpsim` : `enum-edge-router-01`, Cisco IOS `15.7(3)M3`) | Invisible en TCP ; seul 161/udp testé |

Les passerelles `.1` sont des interfaces de Kali : les distinguer des sept cibles.
Une version non identifiée ou une vulnérabilité non démontrée n'est pas à inventer.

## Constat 1

**Partages SMB et base MySQL**

- **Observation et preuve (commande, fichier de sortie ou paquet) :**
  - `smbclient -L //172.22.0.13 -U '%' -N` → partages `public` (lecture invité), `staff` (refus invité)
  - `smbclient //172.22.0.13/staff -U 'jdoe%Summer2024!' -c 'ls; get staff_roster.txt -'` → fichier interne `staff_roster.txt`
  - `mysql -h 172.22.0.12 -u root -p'enumR0ot' --skip-ssl` → base `employees` : salaires + mot de passe backup en clair (`system_config`)
- **Condition d'accès (invité, compte fourni, secret partagé, test de vulnérabilité) :**
  - `public` : invité (*guest*)
  - `staff` : compte employé fourni (`jdoe`)
  - MySQL : compte admin fourni (`root`), audit interne
- **Risque / information réellement accessible :** fuite données RH (salaires) + secret technique (mot de passe backup en clair) → mouvement latéral possible
- **Ce que la preuve ne démontre pas :** accès anonyme à `staff` / MySQL ; validité du mot de passe backup sur un autre service
- **Protection proposée et vérification attendue (y compris l'usage légitime) :**
  - Protection : aucun secret en clair en BDD (gestionnaire de secrets / chiffrement), moindre privilège, pas de `root` partagé, cloisonnement DMZ/LAN, TLS MySQL
  - Vérification : non-admin ne lit pas `system_config` ; accès légitime appli RH conservé

## Constat 2

**SNMPv2c en clair et Apache CVE-2021-41773**

- **Observation et preuve :**
  - `snmpwalk -v2c -c public 172.22.0.14 1.3.6.1.2.1.1` → profil de l'équipement
  - `tshark -r ~/tp2-traces/reseau.pcapng -Y snmp -T fields -e ip.src -e ip.dst -e snmp.community` → community `public` en clair
  - Mission 3 : `curl -sS -I http://127.0.0.1:8080/` → Apache `2.4.49`
  - `curl -sS --path-as-is 'http://127.0.0.1:8080/icons/.%2e/.%2e/.%2e/.%2e/etc/passwd'` → lecture `/etc/passwd` (path traversal)
- **Condition d'accès :**
  - SNMP : secret partagé trivial (`public`), sur le LAN
  - Apache : HTTP direct `127.0.0.1:8080` (2.4.49 + alias `/icons/` sans restriction)
- **Risque / information réellement accessible :**
  - SNMP : inventaire (`enum-edge-router-01`, `noc@enum.lab`, `HQ Datacenter - Rack 12`) + interception passive de la community
  - Apache : lecture de fichiers accessibles au serveur web (`/etc/passwd`)
- **Ce que la preuve ne démontre pas :**
  - SNMP : écriture (SNMP SET), compromission d'un vrai routeur
  - Apache : accès aux mots de passe (`/etc/shadow` non lu), shell (RCE)
- **Protection proposée et vérification attendue :**
  - SNMP : SNMPv3 `authPriv` + ACL limitée à la supervision → `snmpwalk -v2c -c public` échoue, plus de community en clair (`tshark`), supervision OK
  - Apache : version maintenue et corrigée (≥ 2.4.51) + `Require all denied` → `curl --path-as-is` : `400/403/404`, accueil : `200 OK`

## Synthèse

Que corriger en premier, et pourquoi ? (3 lignes maximum)

1. Apache `2.4.49` : CVE-2021-41773 exploitable sans authentification sur un service web.
2. Ensuite : SNMPv3, retrait du mot de passe backup en BDD, cloisonnement.
3. Validation : attaque rejouée → échec ; usage légitime → succès.

## Traces conservées

- Sorties Nmap : `scan-dmz.txt`, `scan-lan.txt`, `scan-redis.txt`
- PCAP et paquet commenté : `reseau.pcapng` (`tcp.flags.syn == 1` vers `172.22.0.13:445` + paquet `snmp` avec `community: public` en clair)
- Preuve pour Moodle : capture + commande + une phrase (matricule `HE202508` visible)
  - Commande : `tshark -r ~/tp2-traces/reseau.pcapng -Y snmp -T fields -e ip.src -e ip.dst -e snmp.community`
  - Explication : community SNMPv2c `public` en clair entre `172.22.0.1` et `172.22.0.14` → interception passive → SNMPv3 (`authPriv`)
