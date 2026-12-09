---
title: Pare-feu pfSense et DMZ
resume: Ajout d'une DMZ sur un pare-feu pfSense pour isoler un serveur web, avec des règles de filtrage entre le LAN, la DMZ et Internet.
categorie: reseau
ordre: 5
contexte: TP en formation, BTS SIO
periode: Novembre 2026
outils: [pfSense, DMZ, NAT, VirtualBox, Linux]
competences: [patrimoine, service]
---
## Objectif

Isoler un serveur web dans une zone à part, la DMZ, pour qu'un pirate qui le prendrait ne puisse pas atteindre le réseau interne. Le serveur doit rester joignable en web depuis le LAN et depuis l'extérieur.

Adressage : LAN 192.168.56.0/24, DMZ 172.16.10.0/24, avec pfSense en .254 sur les deux. Le client est en 192.168.56.50 et le serveur web en 172.16.10.5.

## Ce que j'ai réalisé

- Ajout d'une 3e carte réseau sur pfSense, nommée DMZ, en adresse fixe.
- Bail DHCP fixe pour le poste d'administration et désactivation du DHCP dans la DMZ.
- Alias pour rendre les règles lisibles : ADMIN, SERVEUR_WEB, les réseaux privés et les ports web 80 et 443.
- Règles du LAN : seul l'administrateur accède à l'interface de pfSense et au serveur en SSH, le LAN va sur le serveur web et sur Internet en web uniquement, le reste est bloqué.
- Règles de la DMZ : la DMZ peut sortir sur Internet, mais ne peut pas joindre le LAN.
- Redirection du port 80 du WAN vers le serveur web, pour le rendre joignable de l'extérieur.

**Résultat :** depuis le client, la page du serveur web et Google s'ouvrent, mais les pings sont bloqués. Depuis le serveur, Internet répond mais le LAN ne répond pas.

<div class="preuves">
<figure><a href="/assets/preuves/pfsense/pfsense-regles-lan.jpg"><img src="/assets/preuves/pfsense/pfsense-regles-lan.jpg" alt="Règles du pare-feu sur l'interface LAN" width="940" height="525" loading="lazy"></a><figcaption>Règles du LAN</figcaption></figure>
<figure><a href="/assets/preuves/pfsense/pfsense-regles-dmz.jpg"><img src="/assets/preuves/pfsense/pfsense-regles-dmz.jpg" alt="Règles du pare-feu sur l'interface DMZ" width="940" height="295" loading="lazy"></a><figcaption>Règles de la DMZ</figcaption></figure>
<figure><a href="/assets/preuves/pfsense/pfsense-test-dmz.jpg"><img src="/assets/preuves/pfsense/pfsense-test-dmz.jpg" alt="Depuis la DMZ : ping vers Internet réussi, ping vers le LAN bloqué" width="1196" height="507" loading="lazy"></a><figcaption>La DMZ sort sur Internet, pas vers le LAN</figcaption></figure>
</div>
