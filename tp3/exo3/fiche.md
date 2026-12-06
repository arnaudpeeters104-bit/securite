# Exercice 3 — SYN flood
Arnaud PEETERS HE202508
## Environnement
![conteneurs et adresses](ex3-01-env.png)

| Rôle | Conteneur | IP |
|---|---|---|
| victime | victim | 10.9.0.5 |
| utilisateur | user1 | 10.9.0.6 |
| utilisateur | user2 | 10.9.0.7 |
| attaquant | seed-attacker | sniff br-356cc29de96d |

Service visé : telnet, port 23.

## Protection désactivée
- `net.ipv4.tcp_syncookies = 0`
- file réduite : `tcp_max_syn_backlog = 2`, `somaxconn = 2` → backlog effectif 2, inetd redémarré pour l'appliquer
- port 23 en `LISTEN`

![syncookies à 0, file à 2, service en écoute](ex3-02-protection.png)

## Contrôle avant
![connexion légitime établie, prompt obtenu](ex3-03-avant.png)

## Flood
- Scapy, SYN avec IP source, port source et seq aléatoires
- socket L3 ouverte une seule fois hors boucle
- 10 instances, ~4 000 SYN/s mesurés au tcpdump

![script : SYN aléatoires sur le port 23](ex3-04-script.png)

## Résultat
- file saturée, compteur bloqué au plafond
![SYN_RECV à 4, sources aléatoires](ex3-05-synrecv.png)
- connexion légitime rejetée
![telnet : Connection timed out](ex3-06-echec.png)
- flood arrêté, file vidée, connexion rétablie
![compteur à 0, telnet de nouveau fonctionnel](ex3-07-retour.png)

## Ce que j'ai compris
- vulnérabilité avant authentification : une demi-connexion occupe une place dès le SYN
- source usurpée → le ACK final n'arrive jamais, la place reste prise jusqu'à expiration
- file pleine → SYN du client légitime jeté, plus aucune place
- SYN cookies désactivés → la file est la seule ressource, elle sature en quelques secondes
- T1499.001. CIA : disponibilité

## Défense
- SYN cookies : état encodé dans le seq, aucune place consommée
- backlog plus grand
- SYN proxy en amont
- limitation par IP source, alerte sur pic de SYN_RECV

## Limites
- Task 1.2 (version C) sautée : pas de compilateur dans l'image
- Task 1.3 (SYN cookies) faite en séance
- file abaissée à 2 pour rendre la saturation franche, la valeur par défaut du labo est 128
