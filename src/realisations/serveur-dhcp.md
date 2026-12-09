---
title: Administration d'un serveur DHCP
resume: Installation du rôle DHCP sur Windows Server 2022, création d'une étendue avec exclusions et réservations, puis vérification de l'échange DORA avec Wireshark.
categorie: reseau
ordre: 8
contexte: TP en formation, BTS SIO
periode: Mars 2026
outils: [Windows Server 2022, DHCP, Wireshark, Adressage IP]
competences: [patrimoine, service]
---
## Objectif

Distribuer automatiquement l'adresse IP, la passerelle et le DNS aux postes du réseau local, tout en gardant une adresse fixe pour les équipements qui en ont besoin.

## Ce que j'ai réalisé

- **Adresse fixe pour le serveur** (192.168.3.253) avant d'installer le rôle : un serveur DHCP ne peut pas recevoir lui-même son adresse par DHCP.
- **Installation du rôle DHCP** depuis le Gestionnaire de serveur, puis autorisation du serveur.
- **Création d'une étendue** pour le réseau 192.168.3.0/24, avec un bail de 8 jours, la passerelle 192.168.3.254 et le DNS.
- **Exclusions** de la passerelle (.254) et du serveur (.253), pour que le DHCP ne les distribue jamais à un poste et qu'il n'y ait pas de conflit d'adresses.
- **Réservations** de trois postes par leur adresse MAC : ils reçoivent toujours la même adresse, tout en restant gérés par le DHCP.
- **Vérification avec Wireshark** : on voit les 4 trames de l'échange DORA (Discover, Offer, Request, ACK) entre le client, qui n'a pas encore d'adresse (0.0.0.0), et le serveur.

**Ce que j'en retiens :** une réservation vaut mieux qu'une adresse fixe saisie à la main sur le poste. L'adresse reste notée sur le serveur, et on évite les doublons.

<div class="preuves">
<figure><a href="/assets/preuves/dhcp/dhcp-plage.jpg"><img src="/assets/preuves/dhcp/dhcp-plage.jpg" alt="Plage d'adresses de l'étendue : 192.168.3.1 à 192.168.3.254 en /24" width="520" height="440" loading="lazy"></a><figcaption>Plage de l'étendue</figcaption></figure>
<figure><a href="/assets/preuves/dhcp/dhcp-exclusions.jpg"><img src="/assets/preuves/dhcp/dhcp-exclusions.jpg" alt="Adresses 192.168.3.253 et 192.168.3.254 exclues de l'étendue" width="520" height="439" loading="lazy"></a><figcaption>Exclusions</figcaption></figure>
<figure><a href="/assets/preuves/dhcp/dhcp-reservations.jpg"><img src="/assets/preuves/dhcp/dhcp-reservations.jpg" alt="Trois réservations d'adresses dans la console DHCP" width="178" height="124" loading="lazy"></a><figcaption>Réservations</figcaption></figure>
<figure><a href="/assets/preuves/dhcp/dhcp-dora-wireshark.jpg"><img src="/assets/preuves/dhcp/dhcp-dora-wireshark.jpg" alt="Capture Wireshark des trames DHCP Discover, Offer, Request et ACK" width="1100" height="84" loading="lazy"></a><figcaption>Échange DORA dans Wireshark</figcaption></figure>
</div>
