# Exercice 2 — DNS cache poisoning

ARnaud PEETERS HE202508

## Environnement
![conteneurs et identifiants](ex2-01-env.png)
![interfaces du réseau cible](ex2-01b-interfaces.png)

| Rôle | Conteneur | IP |
|---|---|---|
| serveur DNS local | local-dns-server | 10.9.0.53 |
| utilisateur | user | 10.9.0.5 |
| attaquant | seed-attacker | sniff br-d7317323b989 |
| faux serveur autoritaire | attacker-ns | 10.9.0.153 |

Cible : www.example.net. Fausse A : 10.0.2.5. TTL forgé : 259200 s. Faux NS : ns1/ns2.example.net → 1.2.3.4 / 5.6.7.8.

## Manipulation
- serveur : relais vers l'extérieur, cache, `query-source port 33333` → pas de randomisation de port
- contrôle avant attaque, adresses réelles, TTL 300
- `sudo docker exec -it user-10.9.0.5 dig www.example.net`
- script : sniff de l'interface, réponse forgée avec ID + question du paquet intercepté, `qr=1`, `aa=1`
- A → 10.0.2.5, NS → ns1/ns2.example.net, section additionnelle → 1.2.3.4 / 5.6.7.8

![dig avant empoisonnement : adresses réelles](ex2-02-avant.png)
![variables du script, réponse forgée et construction du NS](ex2-03b-script-ns.png)
![interface substituée et script lancé](ex2-03-script.png)

## Résultat
![dig www.example.net : réponse 10.0.2.5](ex2-04-dig-poisone.png)

- réponse acceptée : flag `aa`, port 53, question exacte
- entrée mise en cache, servie à tous les clients
- TTL 300 → 259200 : durée de tromperie multipliée par 864

## Ce que j'ai compris
- pas d'authentification de l'émetteur, pas de vérification de l'autorité
- ID + question repris du paquet sniffé → indiscernable d'une réponse légitime
- port source fixe → seule inconnue : l'ID de transaction, devinette sur 16 bits
- NS forgé + section additionnelle → délégation de toute la zone, pas seulement www
- T1557. CIA : intégrité (fausse réponse servie), confidentialité (trafic détourné)

## Défense
- DNSSEC
- randomisation du port source et de l'ID
- 0x20 encoding
- DNS over HTTPS/TLS

## Limites
- NS forgés en 1.2.3.4 / 5.6.7.8 : non routables, seule la résolution de www aboutit
- route par défaut laissée vers la passerelle inutilisée 10.9.0.11, sinon l'autoritaire écrase la réponse forgée en quelques secondes
