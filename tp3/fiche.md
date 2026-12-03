# Exercice 1 — ARP cache poisoning et MITM
Arnaud PEETERS HE202508
## Environnement

| Rôle | Conteneur | IP | MAC |
|---|---|---|---|
| victime | A | 10.9.0.5 | 4e:28:a4:55:86:ab |
| serveur telnet | B | 10.9.0.6 | 82:2d:8f:dc:47:be |
| attaquant | M | 10.9.0.105 | ae:e1:f0:3a:ad:f7 |

Scripts Scapy depuis M, capture Wireshark sur l'interface du bridge docker.

## Task 1 — variante A (request forgée, ciblée sur la victime)

Ping préalable pour que le cache contienne la vraie MAC de B :
![arp -n sur A : 10.9.0.6 associée à 82:2d:8f:dc:47:be](ex1-01-arp-avant.png)

    sendp(Ether(dst=MAC_A)/ARP(op=1, psrc=IP_B, hwsrc=MAC_M, pdst=IP_A))

![arp -n sur A : 10.9.0.6 pointe désormais vers ae:e1:f0:3a:ad:f7](ex1-02-arp-apres.png)

L'entrée légitime est écrasée immédiatement, alors que la victime n'a rien demandé.

## Task 1 — variantes B et C

Reply non sollicitée (op=2, hwdst=MAC_A) sur une entrée légitime existante :
![arp -n sur A après la reply : MAC de M en cache](ex1-03-reply-entree.png)

Même reply après arp -d 10.9.0.6 :
![arp -n sur A : l'entrée n'est pas recréée](ex1-04-reply-sans-entree.png)

Gratuitous ARP (psrc=pdst=IP_B, hwdst=ff:ff:ff:ff:ff:ff) sur une entrée existante :
![arp -n sur A après le gratuitous : MAC de M en cache](ex1-05-gratuitous.png)

## Task 2 — MITM sur Telnet

net.ipv4.ip_forward=1, puis empoisonnement des deux sens (A pour B et B pour A) :
![arp -n sur A et sur B : les deux pointent vers la MAC de M](ex1-06-mitm.png)

Connexion Telnet depuis la victime avec un compte réel :

    sudo docker exec -it A-10.9.0.5 telnet 10.9.0.6

![login seed puis mot de passe sur la session Telnet](ex1-07-login-victime.png)

Interception dans Wireshark, Follow TCP Stream sur la session :
![identifiant et mot de passe en clair dans le flux Telnet](ex1-08-wireshark.png)

IP forwarding désactivé pendant la session :

    sysctl -w net.ipv4.ip_forward=0

![session figée après désactivation du forwarding](ex1-09-forwarding-off.png)

## Ce que j'ai compris

ARP n'authentifie pas les réponses : la victime traite la requête forgée comme une
mise à jour légitime. Une reply non sollicitée n'a d'effet que sur une entrée déjà
présente, alors qu'un gratuitous ARP écrase une entrée existante sans sollicitation.
Les trois aboutissent au même résultat : le trafic est détourné vers M, qui le relaie.

T1557.002, T1040. CIA : confidentialité (identifiants lus en clair) et intégrité
(trafic réécrivable, un faux login: récolte les identifiants).

## Ce qui aurait empêché la lecture du mot de passe

Forwarding à 0 (session figée, capture 9), SSH à la place de telnet, telnet sur un
autre port que 23, capture sur la mauvaise interface ou filtre trop étroit, entrée
ARP statique côté victime, ou DHCP snooping + Dynamic ARP Inspection sur le switch.

## Défense

Entrées ARP statiques, DHCP snooping + Dynamic ARP Inspection, segmentation VLAN,
et chiffrement applicatif (SSH) pour que l'interception ne serve à rien.

## Limites

- Variante C testée après arp -d : le gratuitous ne recrée pas l'entrée supprimée.
- Wireshark lancé en arrière-plan au premier essai, capture refaite.
- docker exec refusé sans sudo au premier essai (socket docker).
