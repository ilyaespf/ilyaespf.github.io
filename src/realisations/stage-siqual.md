---
title: Stage réseau et support chez SIQUAL
resume: Cinq semaines dans l'équipe d'assistance d'un prestataire informatique. J'ai traité des tickets de clients, préparé des postes Windows 11 et installé un réseau UniFi avec un pare-feu Sophos.
categorie: pro
cadre: stage1
ordre: 15
contexte: Stage de 1re année de BTS SIO, tuteur M. Legrand
periode: Du 25 mai au 26 juin 2026 (5 semaines)
outils: [Odoo (assistance), Active Directory, Windows Server, Hyper-V, Microsoft 365, Windows 11, ESET Endpoint Security, Sophos Firewall, Sophos Connect, Ubiquiti UniFi, Microsoft Authenticator, Bitwarden, téléphonie IP Yealink]
competences: [patrimoine, incidents, projet, service]
---
## L'entreprise

SIQUAL est un prestataire informatique installé au Petit-Quevilly (Seine-Maritime). L'entreprise gère l'informatique, le Web et la sécurité de PME et de collectivités de la région.

J'ai travaillé dans l'équipe d'assistance. Les clients envoient leurs demandes sous forme de tickets dans Odoo. Chaque ticket est attribué à un technicien, qui le traite à distance ou sur place.

[Mon attestation de stage (PDF)](/assets/docs/Attestation_stage_SIQUAL_Ilyaes_Satirer.pdf)

<p class="note-rgpd">Les captures viennent des systèmes de clients de SIQUAL. J'ai masqué les noms des personnes, les adresses mail et les noms de domaine.</p>

## Missions

### Prendre les appels des clients et créer les tickets

Je répondais aux appels des clients sur un téléphone IP Yealink. Pour chaque appel, je créais un ticket dans Odoo, puis :

- soit je résolvais la demande pendant l'appel, et je clôturais le ticket ;
- soit j'enregistrais la demande dans le ticket pour qu'un autre technicien la traite.

Dans les deux cas, la demande reste tracée : qui a appelé, quel problème, qui s'en occupe et ce qui a été fait.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/telephonie-yealink.jpg"><img src="/assets/preuves/stage-siqual/telephonie-yealink.jpg" alt="Téléphone IP Yealink sur mon poste de travail" width="1050" height="1400" loading="lazy"></a><figcaption>Mon téléphone IP Yealink</figcaption></figure>
</div>

### Donner accès au serveur commun

**Demande :** une salariée d'un client ne pouvait pas ouvrir le serveur de fichiers commun. Le ticket m'a été attribué dans Odoo.

- J'ai retrouvé son compte dans la console Utilisateurs et ordinateurs Active Directory du client.
- Dans l'onglet « Membre de », j'ai vérifié ses groupes et je l'ai ajoutée au groupe de sécurité qui donne accès au partage.

**Résultat :** elle a accès au serveur commun après sa prochaine ouverture de session.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/ticket-odoo.jpg"><img src="/assets/preuves/stage-siqual/ticket-odoo.jpg" alt="Ticket Odoo « Serveur commun » qui m'est attribué" width="1050" height="1400" loading="lazy"></a><figcaption>Le ticket dans Odoo</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/ad-groupes.jpg"><img src="/assets/preuves/stage-siqual/ad-groupes.jpg" alt="Onglet Membre de du compte dans Active Directory" width="1050" height="1400" loading="lazy"></a><figcaption>Ses groupes dans Active Directory</figcaption></figure>
</div>

### Reconnecter un lecteur réseau personnel

**Demande :** un utilisateur ne voyait plus son dossier personnel (lecteur H:) sur son poste.

- J'ai vérifié le dossier de base de son profil dans Active Directory, puis le dossier HOME sur le serveur.
- La commande `net use` montrait que seuls les lecteurs P: et S: étaient connectés.
- J'ai reconnecté le lecteur avec `net use H: \\SRV-POLARIS\HOME\<utilisateur>`.

**Résultat :** le lecteur H: apparaît de nouveau dans l'explorateur, à côté des deux autres.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/net-use.jpg"><img src="/assets/preuves/stage-siqual/net-use.jpg" alt="Invite de commandes : net use avant et après la reconnexion du lecteur H:" width="1050" height="1400" loading="lazy"></a><figcaption>Diagnostic et reconnexion avec net use</figcaption></figure>
</div>

### Redémarrer une machine virtuelle Hyper-V

**Problème :** sur le serveur Hyper-V d'un client, la machine virtuelle SRV-POLARIS ne démarrait plus. Hyper-V affichait une erreur de mémoire insuffisante (0x8007000E).

- L'hôte a 128 Go de mémoire. Trois autres machines virtuelles tournaient déjà (contrôleur de domaine, application métier, serveur TSE).
- SRV-POLARIS avait 75 712 Mo de mémoire statique, plus que ce qui restait de libre sur l'hôte.
- J'ai réduit sa mémoire à 51 200 Mo, puis je l'ai redémarrée.

**Résultat :** SRV-POLARIS est de nouveau en exécution. L'hôte utilise 103 Go sur 128 (81 %).

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/hyperv-erreur.jpg"><img src="/assets/preuves/stage-siqual/hyperv-erreur.jpg" alt="Erreur Hyper-V : mémoire insuffisante au démarrage de SRV-POLARIS" width="1050" height="1400" loading="lazy"></a><figcaption>L'erreur au démarrage</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/hyperv-ram-avant.jpg"><img src="/assets/preuves/stage-siqual/hyperv-ram-avant.jpg" alt="Paramètres mémoire de SRV-POLARIS : 75712 Mo" width="1050" height="1400" loading="lazy"></a><figcaption>Avant : 75 712 Mo</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/hyperv-ram-apres.jpg"><img src="/assets/preuves/stage-siqual/hyperv-ram-apres.jpg" alt="Paramètres mémoire de SRV-POLARIS : 51200 Mo" width="1050" height="1400" loading="lazy"></a><figcaption>Après : 51 200 Mo</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/hyperv-fonctionnel.jpg"><img src="/assets/preuves/stage-siqual/hyperv-fonctionnel.jpg" alt="Gestionnaire Hyper-V : les quatre machines virtuelles en exécution" width="1050" height="1400" loading="lazy"></a><figcaption>Les quatre machines en exécution</figcaption></figure>
</div>

### Configurer le scan vers mail d'un copieur Toshiba

**Demande :** le copieur d'un client devait envoyer les documents numérisés par mail.

- Dans l'interface Web du copieur, j'ai paramétré le client SMTP : serveur smtp.office365.com, port 587, STARTTLS, authentification avec la boîte mail du client.
- Dans Microsoft 365, j'ai vérifié que l'envoi SMTP authentifié était autorisé pour cette boîte.

**Résultat :** le test de connexion du copieur répond « Connexion réussie ».

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/toshiba-smtp.jpg"><img src="/assets/preuves/stage-siqual/toshiba-smtp.jpg" alt="Paramètres du client SMTP du copieur Toshiba et message Connexion réussie" width="1050" height="1400" loading="lazy"></a><figcaption>Client SMTP du copieur et test réussi</figcaption></figure>
</div>

### Créer une liste de distribution Microsoft 365

Pour un client, j'ai créé une liste de distribution dans le centre d'administration Microsoft 365 : nom, propriétaire, membres et adresse mail du groupe. J'ai vérifié le récapitulatif avant de créer le groupe, puis j'ai contrôlé qu'il apparaissait dans la liste.

Les captures de cette mission ne sont pas publiées : elles montrent surtout des noms et des adresses de personnes.

### Préparer un poste client sous Windows 11

Pour un client, j'ai préparé un ordinateur portable neuf avant de le livrer.

- Installation de Windows 11, puis de toutes les mises à jour (pilotes, correctif de sécurité .NET, outil de suppression de logiciels malveillants).
- Désinstallation de McAfee, préinstallé par le fabricant.
- Installation d'ESET Endpoint Security, rattaché à la console ESET du client pour la gestion à distance.
- Installation du client VPN Sophos Connect.
- Création des comptes locaux : un compte d'administration SIQUAL et un compte utilisateur qui doit changer son mot de passe à la première connexion.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/win11-installation.jpg"><img src="/assets/preuves/stage-siqual/win11-installation.jpg" alt="Installation de Windows 11 en cours" width="1050" height="1400" loading="lazy"></a><figcaption>Installation de Windows 11</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/win11-mises-a-jour.jpg"><img src="/assets/preuves/stage-siqual/win11-mises-a-jour.jpg" alt="Windows Update : liste des mises à jour à installer" width="1050" height="1400" loading="lazy"></a><figcaption>Mises à jour</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/win11-mcafee.jpg"><img src="/assets/preuves/stage-siqual/win11-mcafee.jpg" alt="Désinstallation de McAfee" width="1050" height="1400" loading="lazy"></a><figcaption>Désinstallation de McAfee</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/reseau-vpn.jpg"><img src="/assets/preuves/stage-siqual/reseau-vpn.jpg" alt="Installation de Sophos Connect" width="1050" height="1400" loading="lazy"></a><figcaption>Installation de Sophos Connect</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/win11-compte-utilisateur.jpg"><img src="/assets/preuves/stage-siqual/win11-compte-utilisateur.jpg" alt="Création d'un compte utilisateur local" width="1050" height="1400" loading="lazy"></a><figcaption>Compte utilisateur</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/win11-compte-admin.jpg"><img src="/assets/preuves/stage-siqual/win11-compte-admin.jpg" alt="Le compte SIQUAL est membre du groupe Administrateurs" width="1050" height="1400" loading="lazy"></a><figcaption>Compte d'administration</figcaption></figure>
</div>

### Installer un réseau UniFi avec un pare-feu Sophos

Pour un client, j'ai participé à l'installation d'un nouveau réseau : un pare-feu Sophos, un switch et une borne Wi-Fi UniFi.

- Planification de l'installation avec mon tuteur : matériel à préparer, ordre des étapes et tests à faire avant la mise en service.
- Câblage du pare-feu, du switch et de la borne Wi-Fi.
- Configuration initiale du pare-feu Sophos depuis sa console Web. Mon PC était en 172.16.16.20/24, avec le pare-feu (172.16.16.16) en passerelle.
- Test de la connectivité avec `ipconfig` et `ping`.
- Création des réseaux Wi-Fi dans le contrôleur UniFi, puis contrôle de la topologie : switch, borne et clients Wi-Fi 6.

**Résultat :** le réseau fonctionne. Un test de débit en Wi-Fi donne 424 Mbit/s en réception et 319 Mbit/s en envoi.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/reseau-cablage.jpg"><img src="/assets/preuves/stage-siqual/reseau-cablage.jpg" alt="Câblage du pare-feu, du switch et de la borne Wi-Fi" width="480" height="640" loading="lazy"></a><figcaption>Câblage</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/reseau-ipconfig.jpg"><img src="/assets/preuves/stage-siqual/reseau-ipconfig.jpg" alt="ipconfig : adresse 172.16.16.20, passerelle 172.16.16.16" width="480" height="640" loading="lazy"></a><figcaption>Adressage du PC</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/reseau-sophos.jpg"><img src="/assets/preuves/stage-siqual/reseau-sophos.jpg" alt="Fin de la configuration initiale du pare-feu Sophos" width="480" height="640" loading="lazy"></a><figcaption>Fin de la configuration Sophos</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/reseau-ping.jpg"><img src="/assets/preuves/stage-siqual/reseau-ping.jpg" alt="ping 172.16.16.17 : 4 paquets reçus, 0 % de perte" width="480" height="640" loading="lazy"></a><figcaption>Test ping</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/reseau-wifi.jpg"><img src="/assets/preuves/stage-siqual/reseau-wifi.jpg" alt="Création d'un réseau Wi-Fi dans UniFi" width="480" height="640" loading="lazy"></a><figcaption>Création du Wi-Fi</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/reseau-topologie.jpg"><img src="/assets/preuves/stage-siqual/reseau-topologie.jpg" alt="Topologie UniFi : switch, borne Wi-Fi et clients" width="480" height="640" loading="lazy"></a><figcaption>Topologie UniFi</figcaption></figure>
<figure class="preuves__large"><a href="/assets/preuves/stage-siqual/reseau-debit.jpg"><img src="/assets/preuves/stage-siqual/reseau-debit.jpg" alt="Test de débit : 424 Mbit/s en réception, 319 Mbit/s en envoi" width="1400" height="802" loading="lazy"></a><figcaption>Test de débit en Wi-Fi</figcaption></figure>
</div>

### Sécuriser les accès

- Ajout de la double authentification (application Microsoft Authenticator) sur un compte Microsoft 365.
- Droits d'un dossier partagé : lecture et écriture pour l'utilisateur, sans droit d'administration.
- Les identifiants des clients sont rangés dans le coffre-fort Bitwarden de SIQUAL, avec leurs codes de vérification (TOTP). Je n'en publie pas de capture.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/securite-mfa.jpg"><img src="/assets/preuves/stage-siqual/securite-mfa.jpg" alt="Microsoft 365 : application Authenticator ajoutée" width="1050" height="1400" loading="lazy"></a><figcaption>Double authentification</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/securite-permissions.jpg"><img src="/assets/preuves/stage-siqual/securite-permissions.jpg" alt="Éditeur de permissions : lecture et écriture, sans administration" width="1050" height="1400" loading="lazy"></a><figcaption>Droits sur un dossier partagé</figcaption></figure>
</div>

### Refaire une baie de brassage

Chez un client, la baie de brassage devait être rebranchée sur un nouveau switch.

- Installation du nouveau switch TP-Link de 16 ports dans la baie.
- Rebranchement des câbles sur le nouveau switch.
- Reprise du câblage pour que la baie soit propre et lisible.

<div class="preuves">
<figure><a href="/assets/preuves/stage-siqual/baie-brassage.jpg"><img src="/assets/preuves/stage-siqual/baie-brassage.jpg" alt="Baie de brassage avant l'intervention, avec des câbles emmêlés" width="1050" height="1400" loading="lazy"></a><figcaption>Avant</figcaption></figure>
<figure><a href="/assets/preuves/stage-siqual/baie-brassage-apres.jpg"><img src="/assets/preuves/stage-siqual/baie-brassage-apres.jpg" alt="Baie de brassage après l'intervention, avec le nouveau switch TP-Link" width="1050" height="1400" loading="lazy"></a><figcaption>Après, avec le nouveau switch</figcaption></figure>
</div>

## Ce que ce stage m'a apporté

Ce stage m'a montré ce que j'apprends en TP, mais appliqué en entreprise, avec les méthodes et le matériel d'un vrai prestataire : les tickets pour suivre chaque demande, les consoles d'administration des clients, et des équipements comme les pare-feu Sophos ou les bornes UniFi.

J'ai vu comment se passe le travail au quotidien : les appels des clients, les priorités à gérer, les interventions à distance ou sur place, et la nécessité de laisser une trace de tout ce qui est fait.
