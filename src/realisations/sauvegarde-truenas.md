---
title: Serveur de sauvegarde TrueNAS
resume: Installation d'un NAS TrueNAS avec des disques en RAID 1, partage SMB réservé à un utilisateur de sauvegarde et sauvegarde automatique d'un poste Linux chaque soir.
categorie: reseau
ordre: 5
contexte: TP en formation, BTS SIO
periode: Novembre 2026
outils: [TrueNAS, RAID 1, ZFS, SMB, Ubuntu, cron]
competences: [patrimoine, service]
---
## Objectif

Sauvegarder automatiquement les fichiers d'un poste client sur un serveur de stockage, sans perdre les données si un disque tombe en panne.

## Ce que j'ai réalisé

- Deux machines virtuelles sur le même réseau : le NAS TrueNAS (192.168.10.1) et un client Ubuntu (192.168.10.2).
- TrueNAS installé sur un disque de 16 Go. Les deux disques de 20 Go forment un pool `sauvegarde` en miroir (RAID 1) : si un disque lâche, l'autre garde toutes les données.
- Création d'un dataset `clients_backup`, d'un utilisateur `backupuser` et d'un groupe `sauvegardes`. Seuls eux ont les droits sur le dataset.
- Partage SMB du dataset, puis montage du partage sur le client Ubuntu.
- Sauvegarde automatique chaque jour à 18 h avec cron. J'ai d'abord passé le fuseau horaire en Europe/Paris, sinon la tâche se lance à la mauvaise heure.

**Résultat :** pour tester, j'ai réglé la tâche quelques minutes plus tard : le fichier est arrivé tout seul sur le NAS, au nom de `backupuser`. J'ai ensuite remis la tâche à 18 h.

<div class="preuves">
<figure><a href="/assets/preuves/truenas/truenas-pool.jpg"><img src="/assets/preuves/truenas/truenas-pool.jpg" alt="Pool sauvegarde en miroir dans TrueNAS" width="878" height="554" loading="lazy"></a><figcaption>Pool en RAID 1</figcaption></figure>
<figure><a href="/assets/preuves/truenas/truenas-permissions.jpg"><img src="/assets/preuves/truenas/truenas-permissions.jpg" alt="Droits du dataset clients_backup : backupuser et le groupe sauvegardes" width="878" height="554" loading="lazy"></a><figcaption>Droits sur le dataset</figcaption></figure>
<figure><a href="/assets/preuves/truenas/truenas-partage-smb.jpg"><img src="/assets/preuves/truenas/truenas-partage-smb.jpg" alt="Partage SMB SauvegardePartage actif" width="878" height="360" loading="lazy"></a><figcaption>Partage SMB</figcaption></figure>
</div>
