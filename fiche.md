# TP1 — Fiche de renseignement ACME-BE (Arnaud Peeters)

## Trouvailles
| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 |jeton de demo (base64) : QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0= | note.txt |fouille |non |

## Flags
| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | <img width="171" height="181" alt="image" src="https://github.com/user-attachments/assets/b20a9ac5-f19f-45a1-a01c-95a07fffae76" /> | equipe-2024.jpg |en cherchant dans la médiathèque |
| 2 | <img width="594" height="192" alt="Capture d'écran 2026-10-14 154158" src="https://github.com/user-attachments/assets/b5ac086c-e09c-40f4-902c-8b67fb7ada40" /> | procedure-vpn.docx  | en cherchant dans la médiathèque |
| 3 | ACME{html_source_oublie} | code source de la page | voir le code source  |
| 4 |  |  |   |

## Le kit du fraudeur
| Question | Réponse | Source |
|---|---|---|
| Cible (virement) | Nadia Peeters (service comptabilité, `factures@acme-be.example`) | `contact.html` |
| Identité usurpée | Jean Lefevre (CEO) | `equipe.html` |
| E-mail imité (déduit) | `j.lefevre@acme-be.example` | Format `initiale.nom@acme-be.example` (`equipe.html`) |
| Moment d'attaque | 17–20 novembre (salon EuroElec Munich, joignable uniquement par mail), idéalement le vendredi (jour des paiements) | `blog.html`, `contact.html` |
| Détails internes crédibles | 1. Migration VPN en cours par Sophie Maes (IT) + `procedure-vpn.docx` <br> 2. Déplacement au salon EuroElec 2026 à Munich / paiements traités le vendredi | `blog.html`, `equipe.html`, `contact.html` |
| Portail visé | `http://localhost:8080/webmail.html` (sans HTTPS ni MFA en attendant la migration VPN) | `webmail.html` |

## Le phishing kit (mission 6)
* **Indice du faux portail :** URL dans la barre d'adresse (`http://127.0.0.1` ≠ `http://localhost:8080/webmail.html`, absence de HTTPS valide).
* **Protection MFA :** identifiants capturés inutilisables seuls sans le 2e facteur (app d'auth / clé FIDO2).
* **Protection gestionnaire de mots de passe :** vérification stricte du domaine → pas d'autocomplétion sur un faux site → alerte immédiate.

## Recommandations pour ACME (3, dont une anti-phishing)
1. **Métadonnées :** nettoyage systématique avant publication (`mat2`) sur photos/docs (suppression GPS, auteurs, comptes Windows).
2. **Hygiène web :** retrait des commentaires HTML (`index.html`, `webmail.html`), fichiers oubliés (`notes.txt`, `robots.txt` / `/interne-old/`) et dates d'absence du CEO.
3. **Anti-phishing / fraude au CEO :** activer HTTPS + MFA (FIDO2/Passkeys) sur le webmail + gestionnaire de mots de passe + double validation téléphonique pour tout virement urgent.

## Une action pour moi
Gestionnaire de mots de passe + MFA sur comptes critiques (mail, banque, GitHub) + suppression des anciens comptes liés au même pseudo.
