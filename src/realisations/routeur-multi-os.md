---
title: Câblage d'une baie et déploiement de trois systèmes
resume: Câblage et test d'une baie de brassage, installation de Windows 11, Windows Server 2022 et Debian 13 depuis une clé USB Ventoy, puis clonage d'un poste avec Clonezilla.
categorie: reseau
ordre: 1
contexte: TP en formation, BTS SIO
periode: Septembre 2026
outils: [Baie de brassage, Switch Cisco, Ventoy, Windows 11, Windows Server 2022, Debian 13, LVM, Clonezilla]
competences: [patrimoine, service]
---
## Objectif

Préparer un petit environnement de test comme dans une entreprise : un réseau câblé qui fonctionne, puis un poste client, un serveur Windows et un serveur Linux.

## Ce que j'ai réalisé

- **Câblage de la baie** : raccordement des prises murales au bandeau de brassage, puis brassage vers les switchs (un HP et un Cisco Catalyst).
- **Test de chaque port** avant de l'utiliser : obtention d'une adresse IP, ping vers une adresse publique, puis ouverture d'une page web.
- **Une clé USB pour tous les systèmes** avec Ventoy : on copie les ISO sur la clé et on choisit au démarrage. Il a fallu désactiver le Secure Boot, car Ventoy n'est pas signé.
- **Installation de Windows 11** (poste client) et de **Windows Server 2022** (serveur, en version graphique pour l'administration).
- **Installation de Debian 13** avec un partitionnement LVM : `/`, `/home`, `/var` et le swap sont des volumes logiques. On peut agrandir `/var` plus tard sans tout réinstaller.
- **Clonage avec Clonezilla** : capture du disque d'un premier PC dans une image, puis restauration sur un second PC. Le second poste est prêt sans refaire l'installation.

**Ce que j'en retiens :** l'installation depuis une ISO convient pour un poste unique. Pour plusieurs postes identiques, le clonage fait gagner beaucoup de temps.

<div class="preuves">
<figure><a href="/assets/preuves/multi-os/baie-ecole.jpg"><img src="/assets/preuves/multi-os/baie-ecole.jpg" alt="Baie murale avec bandeau de brassage, switchs et bandeau d'alimentation" width="788" height="1400" loading="lazy"></a><figcaption>La baie après câblage</figcaption></figure>
<figure><a href="/assets/preuves/multi-os/partitions-windows.jpg"><img src="/assets/preuves/multi-os/partitions-windows.jpg" alt="Schéma des partitions de Windows 11 : EFI, MSR, C: et récupération" width="1173" height="390" loading="lazy"></a><figcaption>Partitions de Windows 11</figcaption></figure>
<figure><a href="/assets/preuves/multi-os/partitions-debian-lvm.jpg"><img src="/assets/preuves/multi-os/partitions-debian-lvm.jpg" alt="Schéma des partitions de Debian 13 avec LVM" width="1173" height="390" loading="lazy"></a><figcaption>Partitions de Debian 13 avec LVM</figcaption></figure>
</div>
