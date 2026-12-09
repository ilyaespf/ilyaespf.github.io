---
title: Chiffrement des emails et des fichiers
resume: Échange d'emails chiffrés avec OpenPGP dans Thunderbird, vérification de l'intégrité des fichiers par empreinte SHA-256, et chiffrement d'un volume avec BitLocker en mesurant l'effet sur les performances.
categorie: reseau
ordre: 10
contexte: TP en formation, BTS SIO
periode: Novembre 2025 et mai 2026
outils: [Thunderbird, OpenPGP, BitLocker, PowerShell, SHA-256]
competences: [patrimoine]
---
## Objectif

Protéger les données de deux façons : la confidentialité (seule la bonne personne peut lire) et l'intégrité (on sait si un fichier a été modifié).

## Ce que j'ai réalisé

**Emails chiffrés avec Thunderbird**

- Génération d'une paire de clés OpenPGP : la clé publique sert aux autres pour me chiffrer un message, la clé privée me sert à le déchiffrer.
- Échange des clés publiques avec mon binôme, puis envoi d'un message chiffré.
- Comparaison des protocoles : SMTP pour l'envoi, POP qui télécharge les messages sur le poste, IMAP qui les laisse sur le serveur pour y accéder depuis plusieurs appareils.

**Intégrité des fichiers**

- Calcul de l'empreinte d'un fichier téléchargé avec `Get-FileHash` sous Windows et `sha256sum` sous Linux, puis comparaison avec la valeur du site officiel. Si elles diffèrent, le fichier a été modifié et on ne l'installe pas.
- SHA-256 plutôt que MD5, qui est trop ancien et n'est plus considéré comme sûr.

**Chiffrement d'un volume avec BitLocker**

- Chiffrement d'un volume de 1,5 Go en AES 128, protégé par mot de passe, et vérification de son état avec `manage-bde` avant et après.
- Mesure du temps de copie d'un fichier de 1 Go avec `Measure-Command` : 0,7 seconde avant le chiffrement, 46,5 secondes après dans mon test.

**Ce que j'en retiens :** une empreinte prouve qu'un fichier n'a pas été modifié, mais elle ne cache pas son contenu. Pour la confidentialité, il faut chiffrer. Et la clé de récupération BitLocker doit être sauvegardée ailleurs : sans elle, les données sont perdues.

<div class="preuves">
<figure><a href="/assets/preuves/chiffrement/bitlocker-avant.jpg"><img src="/assets/preuves/chiffrement/bitlocker-avant.jpg" alt="État BitLocker du volume avant chiffrement : intégralement déchiffré, protection désactivée" width="756" height="452" loading="lazy"></a><figcaption>Volume avant chiffrement</figcaption></figure>
<figure><a href="/assets/preuves/chiffrement/bitlocker-apres.jpg"><img src="/assets/preuves/chiffrement/bitlocker-apres.jpg" alt="État BitLocker du volume après chiffrement : 100 %, AES 128, protection activée" width="782" height="409" loading="lazy"></a><figcaption>Volume chiffré en AES 128</figcaption></figure>
<figure><a href="/assets/preuves/chiffrement/bitlocker-temps-copie.jpg"><img src="/assets/preuves/chiffrement/bitlocker-temps-copie.jpg" alt="Tableau des temps de copie : 715 millisecondes avant, 46,537 secondes après chiffrement" width="1562" height="195" loading="lazy"></a><figcaption>Temps de copie mesurés</figcaption></figure>
</div>
