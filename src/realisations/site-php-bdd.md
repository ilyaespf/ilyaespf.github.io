---
title: Site web dynamique PHP et MySQL
resume: "Premier site en PHP relié à une base MySQL : la liste des classes et des étudiants est construite depuis la base, avec une fiche détaillée pour chaque étudiant."
categorie: bdd
ordre: 12
contexte: TP en formation, BTS SIO
periode: Décembre 2025 à janvier 2026
outils: [PHP, MySQL, HTML, CSS, WAMP]
competences: [presence]
---
## Objectif

Relier un site web à une base de données, pour que les pages affichent ce qui est enregistré au lieu d'un contenu écrit à la main.

## Ce que j'ai réalisé

- **Connexion à la base** `isa_bdetudiant` avec `mysqli`, sur un serveur WAMP.
- **Premières pages de test** : la liste des classes, puis celle des étudiants, affichées en parcourant les résultats avec une boucle `while`.
- **Un menu de navigation commun**, inclus dans chaque page avec `include` : il affiche chaque classe, puis ses étudiants triés par nom grâce à une jointure entre les tables `etudiant` et `classe`.
- **Une fiche par étudiant** : chaque nom du menu est un lien `isa_DetailEtudiant.php?id=...`, et la page affiche le nom, l'adresse, le code postal et la ville de l'étudiant choisi.

Les données sont un jeu d'exemple fourni pour le TP, sans vraies personnes.

**Ce que j'améliorerais :** l'identifiant est pris dans l'adresse et collé dans la requête. Il faudrait une requête préparée pour éviter l'injection SQL. J'ai repris la même structure, menu commun et page de détail, pour le [site CyberNews](/realisations/site-cybernews/).

<div class="preuves">
<figure><a href="/assets/preuves/php/php-fiche-etudiant.jpg"><img src="/assets/preuves/php/php-fiche-etudiant.jpg" alt="Menu des classes et des étudiants généré depuis la base, avec la fiche d'un étudiant" width="1280" height="900" loading="lazy"></a><figcaption>Menu généré depuis la base et fiche étudiant</figcaption></figure>
</div>
