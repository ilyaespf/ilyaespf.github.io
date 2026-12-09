---
title: Segmentation du réseau d'une mairie en VLAN
resume: Découpage d'un réseau plat en 5 VLAN sur un switch Cisco et un routeur, avec un DHCP centralisé sur Windows Server grâce au relais DHCP.
categorie: reseau
ordre: 2
contexte: Atelier professionnel (AP) en groupe, cas de la mairie d'Évreux
periode: Septembre 2026
outils: [Switch Cisco, Routeur, VLAN, Windows Server, DHCP, Relais DHCP]
competences: [patrimoine, projet, service]
---
## Objectif

Les bâtiments de la mairie fonctionnaient sur un réseau plat. Il fallait le découper en 5 segments, chacun avec un accès à Internet : Serveurs (VLAN 36), Utilisateurs (37), Wi-Fi (38), Téléphonie (39) et Secours (40). Le réseau 192.168.30.0/24 reste celui de l'administration. Le numéro de VLAN correspond au 3e octet de l'adresse, la passerelle est en .254 et le switch en .253.

C'est un atelier professionnel réalisé en groupe sur 2 semaines (8 heures) : nous sommes partis du cahier des charges de la mairie, nous avons relevé l'état du réseau avant de le modifier, puis nous avons avancé étape par étape en testant chaque VLAN.

## Ce que j'ai réalisé

- État des lieux avant modification : WAN du routeur, configuration IP du serveur (192.168.30.240, domaine grp3.local) et zones DNS.
- Création des 5 VLAN sur le switch Cisco. Les ports GE1 à GE15 sont en mode Access pour les postes, et le port GE16 en Trunk vers le routeur.
- Création d'un réseau par VLAN sur le routeur, avec sa passerelle (par exemple 192.168.37.254 pour le VLAN 37).
- Centralisation du DHCP sur le contrôleur de domaine : le switch a une adresse dans chaque VLAN et relaie les demandes DHCP vers le serveur. Une demande DHCP est un broadcast, qui ne traverse pas les VLAN sans relais.
- Une étendue par VLAN sur Windows Server, avec les options 003 (passerelle), 006 (DNS) et 015 (domaine). J'ai désactivé le DHCP du routeur pour éviter que deux serveurs répondent.
- Préparation des règles de filtrage entre VLAN : l'administration et l'accès au serveur sont autorisés, le Wi-Fi, la téléphonie et le secours ne peuvent pas joindre les autres VLAN.
- Sauvegarde des configurations du switch et du routeur.

**Résultat :** chaque VLAN reçoit une adresse automatiquement et accède à Internet. Un PC branché sur GE3 reçoit 192.168.37.1, et depuis le VLAN 38 les pings vers 8.8.8.8 et google.fr répondent. Il restait à finaliser les règles de filtrage et à tester les blocages entre VLAN.

<div class="preuves">
<figure><a href="/assets/preuves/vlan/vlan-ports.jpg"><img src="/assets/preuves/vlan/vlan-ports.jpg" alt="Affectation des ports du switch aux VLAN 36 à 40" width="598" height="562" loading="lazy"></a><figcaption>Ports du switch par VLAN</figcaption></figure>
<figure><a href="/assets/preuves/vlan/vlan-reseaux-routeur.jpg"><img src="/assets/preuves/vlan/vlan-reseaux-routeur.jpg" alt="Réseaux créés sur le routeur, un par VLAN" width="1125" height="1120" loading="lazy"></a><figcaption>Un réseau par VLAN sur le routeur</figcaption></figure>
<figure><a href="/assets/preuves/vlan/vlan-etendues-dhcp.jpg"><img src="/assets/preuves/vlan/vlan-etendues-dhcp.jpg" alt="Console DHCP de Windows Server avec une étendue par VLAN" width="1035" height="820" loading="lazy"></a><figcaption>Une étendue DHCP par VLAN</figcaption></figure>
<figure><a href="/assets/preuves/vlan/vlan-ipconfig.jpg"><img src="/assets/preuves/vlan/vlan-ipconfig.jpg" alt="ipconfig : le PC reçoit 192.168.37.1 dans le VLAN 37" width="1065" height="780" loading="lazy"></a><figcaption>Adresse reçue dans le VLAN 37</figcaption></figure>
<figure><a href="/assets/preuves/vlan/vlan-ping-internet.jpg"><img src="/assets/preuves/vlan/vlan-ping-internet.jpg" alt="Pings vers 8.8.8.8 et google.fr réussis depuis le VLAN 38" width="1045" height="890" loading="lazy"></a><figcaption>Accès à Internet depuis le VLAN 38</figcaption></figure>
</div>
