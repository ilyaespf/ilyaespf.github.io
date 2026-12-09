---
title: "Chiffrement : après des découvertes faites avec l'IA, la NSA et Google poussent à abandonner les clés P-256"
resume: "Début décembre 2026, Anthropic et OpenAI ont signalé au gouvernement américain des failles dans une partie de la cryptographie utilisée aujourd'hui. La NSA demande de passer immédiatement à la cryptographie post-quantique, et Chrome ne fera plus confiance aux autorités de certification en ECDSA P-256 à partir du 15 mars 2027."
date: 2026-12-09T18:00:00+01:00
evenement: 2 au 7 décembre 2026
axe: 3
sources:
  - titre: "Chrome et P-256 : que faire avant le 15 mars 2027"
    media: SFEIR
    url: https://www.sfeir.com/articles/chrome-p-256-autorites-certification-15-mars-2027/
  - titre: "Chiffrement Internet en danger : ce que la NSA a vraiment annoncé"
    media: Presse83
    url: https://presse83.fr/2026/12/09/chiffrement-internet-en-danger-ce-que-la-nsa-a-vraiment-annonce/economie/lperard/
  - titre: "Google and Microsoft plan P-256 trust policy shifts by March 2027"
    media: Silicon Report
    url: https://www.siliconreport.com/google-and-microsoft-plan-p-256-trust-policy-shifts-by-march-2027
  - titre: "Google rushed to replace its P-256 signing key in Chrome 11 days before the NSA's AI cryptography warning"
    media: XDA Developers
    url: https://www.xda-developers.com/google-rushed-replace-cryptographic-signing-key-chrome-before-nsa/
---
## Les faits

Anthropic et OpenAI ont annoncé que leurs chercheurs avaient trouvé, chacun de leur côté et à l'aide de modèles d'IA non publiés, des faiblesses mathématiques dans des systèmes de chiffrement utilisés aujourd'hui. Ils les ont transmises au gouvernement américain.

Le 2 décembre 2026, la NSA a publié un avis qui demande aux opérateurs et fournisseurs des systèmes sensibles américains de passer immédiatement à la cryptographie post-quantique. Le même jour, une déclaration commune de la NSA, de la CISA et de la Maison-Blanche (ONCD) précise que ces découvertes touchent une partie de la cryptographie en usage, mais ne représentent pas une menace « immédiate et généralisée ». Plusieurs grandes entreprises, dont Google, Microsoft et Cloudflare, soutiennent la démarche.

Le 3 décembre, Google a annoncé que Chrome ne fera plus confiance, à partir du 15 mars 2027, aux autorités de certification qui utilisent une clé ECDSA P-256. Un site dont la chaîne de certificats contient une telle autorité affichera alors une alerte en plein écran. Google encourage aussi à remplacer les clés P-256 des certificats de serveur, sans date limite, et recommande des autorités en P-384 ou en RSA 3072 bits. Selon Silicon Report, Microsoft retirerait de son côté la confiance de Windows envers les racines P-256 en février 2027. Les autres sources n'ont pas trouvé d'annonce de Microsoft.

Aucune source officielle ne dit quel algorithme est cassé, ni si P-256 l'est vraiment. Ce sont des rumeurs, relayées notamment par le cryptographe Bruce Schneier, qui citent P-256. Aucune source ne dit non plus que RSA est cassé.

## Ce que j'en retiens

- Un algorithme de chiffrement n'est pas sûr pour toujours. Il faut savoir quels algorithmes et quelles clés on utilise (certificats, VPN, signature de code, PKI interne) pour pouvoir les remplacer vite le jour où l'un d'eux est fragilisé.
- Un certificat de site dépend de toute sa chaîne. Même avec une clé RSA, un certificat signé par une autorité en P-256 sera refusé par Chrome. Il faut donc contrôler chaque intermédiaire, pas seulement le certificat du serveur.
- Quand une clé est soupçonnée d'être compromise, on la remplace : on génère une nouvelle clé, on demande un nouveau certificat et on révoque l'ancien.
- La cryptographie post-quantique arrive dès maintenant dans les navigateurs, avec l'échange de clés hybride X25519MLKEM768.
