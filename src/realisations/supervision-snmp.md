---
title: Supervision des équipements réseau avec SNMP
resume: Configuration de SNMP sur un switch et des routeurs Cisco, puis interrogation de leurs informations et réception d'alertes depuis un poste de supervision.
categorie: reseau
ordre: 7
contexte: TP en formation, BTS SIO
periode: Décembre 2026
outils: [SNMP v2c, Cisco IOS, Packet Tracer, MIB]
competences: [patrimoine, incidents]
---
## Objectif

Surveiller les équipements du réseau depuis un seul poste : connaître leur état, et être prévenu tout de suite quand quelque chose change.

## Ce que j'ai réalisé

- Configuration d'un switch en agent SNMP, avec une communauté en lecture seule, et installation d'un gestionnaire SNMP sur un poste.
- Réception des alertes (traps) envoyées par le switch quand sa configuration change : l'administrateur est prévenu tout de suite, sans attendre qu'un utilisateur signale le problème. Décodage de leurs codes (OID) : changement de configuration, fait en ligne de commande, de la running-config vers la startup-config.
- Sur Packet Tracer, réseau avec un switch et deux routeurs : adressage, route vers le LAN et SNMP sur chaque équipement.
- Interrogation des 3 équipements depuis le MIB Browser : durée de fonctionnement (sysUpTime) et description du système (sysDescr).

**Ce que j'en retiens :** en SNMP v2c, la communauté circule en clair. Je la laisse donc en lecture seule : quelqu'un qui l'intercepte peut lire les informations, mais pas modifier la configuration des équipements.

<div class="preuves">
<figure><a href="/assets/preuves/snmp/snmp-topologie.jpg"><img src="/assets/preuves/snmp/snmp-topologie.jpg" alt="Topologie Packet Tracer : PC, switch et deux routeurs" width="958" height="357" loading="lazy"></a><figcaption>Topologie</figcaption></figure>
<figure><a href="/assets/preuves/snmp/snmp-config-switch.jpg"><img src="/assets/preuves/snmp/snmp-config-switch.jpg" alt="Configuration de l'adresse et de la communauté SNMP sur le switch" width="587" height="265" loading="lazy"></a><figcaption>SNMP sur le switch</figcaption></figure>
<figure><a href="/assets/preuves/snmp/snmp-mib-browser.jpg"><img src="/assets/preuves/snmp/snmp-mib-browser.jpg" alt="MIB Browser : sysUpTime du routeur" width="902" height="282" loading="lazy"></a><figcaption>Interrogation de la MIB</figcaption></figure>
</div>
