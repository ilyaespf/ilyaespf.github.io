---
title: Installation de GLPI et inventaire automatique du parc
resume: Installation d'un serveur LAMP et de GLPI 11 sous Debian, puis déploiement de l'agent GLPI par GPO pour inventorier automatiquement les postes du domaine.
categorie: reseau
ordre: 3
contexte: TP en formation, BTS SIO
periode: Septembre à octobre 2026
outils: [Debian, Apache, PHP, MariaDB, GLPI 11, Agent GLPI, Active Directory, GPO]
competences: [patrimoine, incidents, service]
---
## Objectif

Mettre en place GLPI, l'outil qui sert à la fois à suivre les demandes des utilisateurs par tickets et à tenir l'inventaire du parc informatique. Ensuite, faire remonter automatiquement l'inventaire des postes du domaine.

## Installation du serveur LAMP et de GLPI

- Installation d'Apache, de PHP 8 avec les extensions demandées par GLPI, et de MariaDB sur Debian.
- Sécurisation de MariaDB avec `mariadb-secure-installation` : suppression des utilisateurs anonymes, pas de connexion root à distance, suppression de la base de test.
- Création de la base `glpi` et d'un utilisateur dédié qui n'a des droits que sur cette base.
- Configuration d'un site Apache qui pointe sur le dossier `public` de GLPI, comme le demande GLPI 11, avec le module de réécriture d'URL.
- Installation de GLPI 11.0.9 depuis le navigateur.
- Après l'installation : changement des mots de passe des comptes par défaut, suppression du fichier `install.php`, et ajout d'une tâche cron qui lance les actions automatiques de GLPI.

## Inventaire automatique par GPO

- Sur le contrôleur de domaine : création d'une unité d'organisation pour les postes et jonction du poste client Windows 11 au domaine.
- Partage du fichier d'installation `.msi` de l'agent GLPI, puis création d'une GPO qui installe l'agent sur les postes de cette unité d'organisation.
- Activation de l'inventaire dans GLPI.

**Résultat :** GLPI répond et ses services sont actifs. Le poste client remonte tout seul dans le parc, avec son fabricant, son modèle et son système d'exploitation.

<div class="preuves">
<figure><a href="/assets/preuves/glpi/glpi-connexion-bdd.jpg"><img src="/assets/preuves/glpi/glpi-connexion-bdd.jpg" alt="Installation de GLPI : connexion à la base de données" width="800" height="504" loading="lazy"></a><figcaption>Connexion à la base</figcaption></figure>
<figure><a href="/assets/preuves/glpi/glpi-installation-terminee.jpg"><img src="/assets/preuves/glpi/glpi-installation-terminee.jpg" alt="Installation de GLPI terminée" width="800" height="441" loading="lazy"></a><figcaption>Installation terminée</figcaption></figure>
<figure><a href="/assets/preuves/glpi/glpi-tableau-de-bord.jpg"><img src="/assets/preuves/glpi/glpi-tableau-de-bord.jpg" alt="Tableau de bord de GLPI après la connexion" width="1242" height="714" loading="lazy"></a><figcaption>Tableau de bord</figcaption></figure>
<figure><a href="/assets/preuves/glpi/glpi-inventaire.jpg"><img src="/assets/preuves/glpi/glpi-inventaire.jpg" alt="Parc GLPI : le poste PC-ISA sous Windows 11 Professionnel remonté par l'agent" width="1100" height="587" loading="lazy"></a><figcaption>Le poste remonté par l'agent</figcaption></figure>
</div>
