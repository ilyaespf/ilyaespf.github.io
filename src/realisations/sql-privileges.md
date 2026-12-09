---
title: Gestion des privilèges SQL
resume: Création d'un compte MySQL limité à une seule table de la base GPann, avec seulement les droits de lecture et d'écriture, puis test d'une action interdite.
categorie: bdd
ordre: 11
contexte: TP en formation, BTS SIO
periode: Février 2026
outils: [MySQL, phpMyAdmin, SQL]
competences: [patrimoine]
---
## Objectif

Contrôler qui peut lire ou modifier quoi dans une base de données. Chaque compte reçoit seulement les droits dont il a besoin : c'est le principe du moindre privilège.

## Ce que j'ai réalisé

- **Test d'un compte limité** : avec l'utilisateur `UtilGpann`, j'ai essayé de créer une table. MySQL refuse avec l'erreur #1142, car ce compte n'a pas le droit `CREATE`.
- **Création d'un compte dédié** `isa_GPannAnnonce` pour l'application qui gère les annonces.
- **Droits sur une seule table** : `SELECT`, `INSERT`, `UPDATE` et `DELETE` sur `t_annonce`, et rien d'autre. Ce compte ne peut ni supprimer la table (`DROP`), ni modifier sa structure (`ALTER`), ni donner des droits à d'autres (`GRANT`).
- **Convention de nommage** des colonnes : chaque nom commence par le préfixe de sa table (`ANN_Titre`, `CAT_IdCategorie`, `ETA_IdEtat`). On voit tout de suite d'où vient une donnée, et les clés étrangères se repèrent facilement.

**Ce que j'en retiens :** si le compte d'une application est piraté, l'attaquant n'a que les droits de ce compte. Avec une seule table et quatre droits, les dégâts restent limités.

<div class="preuves">
<figure><a href="/assets/preuves/sql/sql-create-refuse.jpg"><img src="/assets/preuves/sql/sql-create-refuse.jpg" alt="Erreur #1142 : la commande CREATE est interdite à l'utilisateur UtilGpann" width="1400" height="417" loading="lazy"></a><figcaption>Création de table refusée</figcaption></figure>
<figure><a href="/assets/preuves/sql/sql-grant-t-annonce.jpg"><img src="/assets/preuves/sql/sql-grant-t-annonce.jpg" alt="GRANT SELECT, INSERT, UPDATE, DELETE sur gpann.t_annonce au compte isa_GPannAnnonce" width="1277" height="791" loading="lazy"></a><figcaption>Droits limités à la table t_annonce</figcaption></figure>
<figure><a href="/assets/preuves/sql/sql-base-gpann.jpg"><img src="/assets/preuves/sql/sql-base-gpann.jpg" alt="Ce que voit le compte : la base gpann avec la seule table t_annonce" width="296" height="243" loading="lazy"></a><figcaption>Ce que voit le compte</figcaption></figure>
</div>
