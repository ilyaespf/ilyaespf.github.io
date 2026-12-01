---
title: "Pare-feu Palo Alto : deux failles enchaînées donnent les droits root aux attaquants via l'interface d'administration"
resume: "Le 25 novembre 2026, Palo Alto Networks a confirmé que des pare-feu PAN-OS dont l'interface d'administration était exposée sur Internet ont été piratés. Les attaquants combinent PHP2Shell, une faille de PHP, et Fragnesia, une faille du noyau Linux corrigée depuis mai mais pas encore intégrée aux mises à jour d'octobre."
date: 2026-12-01T19:28:00+01:00
evenement: 25 novembre 2026
axe: 2
sources:
  - titre: "Bulletin d'actualité CERTFR-2026-ACT-050"
    media: CERT-FR (ANSSI)
    url: https://www.cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-050
  - titre: "Failles PHP critiques exploitées dans PAN-OS de Palo Alto"
    media: ITdaily
    url: https://itdaily.fr/nouvelles/securite/failles-php-critiques-pan-os
  - titre: "Palo Alto confirms Fragnesia exploitation against firewalls in PHP2Shell attacks"
    media: CSO Online
    url: https://www.csoonline.com/article/4253600/palo-alto-confirms-fragnesia-exploitation-against-firewalls-in-php2shell-attacks.html
---
## Les faits

Le 25 novembre 2026, Palo Alto Networks a publié le bulletin PAN-SA-2026-0015 et confirmé que des pirates exploitent ses pare-feu sous PAN-OS. La porte d'entrée s'appelle PHP2Shell (CVE-2026-109618 et CVE-2026-109619) : deux failles critiques, notées 9,2, dans le moteur PHP qui fait tourner l'interface web d'administration du pare-feu. Elles permettent d'exécuter du code à distance. Le CERT-FR range cette vulnérabilité parmi les failles critiques exploitées dans son bulletin hebdomadaire du 30 novembre.

PHP2Shell seul ne donne que les droits du service web. Pour aller plus loin, les attaquants l'enchaînent avec Fragnesia (CVE-2026-46300), une faille du noyau Linux qui permet à un utilisateur aux droits limités de devenir root. Elle avait été rendue publique et corrigée dans Linux en mai, mais les mises à jour PAN-OS publiées fin octobre contre PHP2Shell ne contenaient pas ce correctif du noyau : il n'arrive qu'environ six mois après sa sortie côté Linux. Selon la société Dream Security, qui a décrit ces attaques fin octobre, les pirates ont ensuite rebondi vers les réseaux internes et volé des identifiants, des clés privées et des informations sur la topologie du réseau.

Toutes les attaques observées visaient des pare-feu dont l'interface d'administration était joignable depuis Internet, une configuration que l'éditeur déconseille. Palo Alto demande de mettre à jour immédiatement ces équipements et de limiter l'accès à l'administration à des adresses IP internes de confiance. Les pare-feu déjà protégés de cette façon peuvent être mis à jour à la prochaine fenêtre de maintenance. Les passerelles Check Point ont elles aussi été visées en novembre par PHP2Shell, combinée à une autre élévation de privilèges, avec dans certains cas le déploiement d'un logiciel destructeur.

## Ce que j'en retiens

- L'interface d'administration d'un pare-feu ne doit jamais être accessible depuis Internet : elle se place sur un réseau de gestion dédié (VLAN d'administration ou port hors bande), joignable seulement par VPN ou depuis un bastion, avec une liste d'adresses IP autorisées. Il faut aussi vérifier qu'aucune interface côté WAN ne porte de profil de gestion.
- Un pare-feu est aussi un serveur Linux avec PHP et d'autres composants tiers : il doit figurer dans l'inventaire et dans le plan de mises à jour comme n'importe quel serveur, avec un suivi des bulletins de l'éditeur et du CERT-FR.
- Appliquer un correctif ne clôt pas forcément le sujet : quand des failles sont enchaînées, il faut vérifier que la version installée corrige chacune d'elles, et relire le bulletin quand il est mis à jour.
- Si un équipement exposé a pu être compromis, la mise à jour ne suffit pas : il faut changer les mots de passe, les certificats et les clés, rechercher des accès persistants et, en cas de doute, réinstaller à partir d'une image saine.
