---
title: Site CyberNews
resume: Site d'actualités sur la cybersécurité en PHP et MySQL, avec un menu généré depuis la base et une page de détail par article, alimenté de septembre 2025 à mai 2026.
categorie: web
ordre: 13
contexte: Projet en formation, BTS SIO
periode: Depuis octobre 2025
outils: [PHP, MySQL, HTML, CSS, phpMyAdmin, WAMP]
competences: [presence, projet]
---
## Objectif

Publier une veille sur la cybersécurité et la protection des données sous forme de site, et la tenir à jour tout au long de l'année.

## Ce que j'ai réalisé

- **Une base MySQL à deux tables** : `isa_categorie` et `isa_news`, reliées par une clé étrangère. Chaque article a un titre, un titre court pour le menu, un auteur, une date, un résumé, le lien vers la source et un PDF.
- **Un menu généré automatiquement** : pour chaque catégorie, le site affiche la liste de ses articles, du plus récent au plus ancien. Un nouvel article apparaît dans le menu dès qu'il est ajouté à la base.
- **Une page de détail** qui récupère l'article et sa catégorie avec une jointure, puis affiche le résumé, la source et le PDF à télécharger.
- **Le suivi sur l'année** : 18 articles publiés de septembre 2025 à mai 2026, répartis en trois catégories (cybersécurité et infrastructures, financement, régulation de l'IA et des données).

```sql
SELECT titre_news, auteur_news, date_news, resume_news, lien_news, pdf_news,
       cat.categorie_news AS nom_categorie
FROM isa_news AS news
INNER JOIN isa_categorie AS cat ON news.id_categorie = cat.id_categorie
WHERE news.id_news = ...
```

**Ce que j'améliorerais :** l'identifiant de l'article, pris dans l'adresse, est collé tel quel dans la requête SQL. C'est une porte ouverte à l'injection SQL. Il faudrait une requête préparée. Le site n'est pas non plus adapté aux mobiles.

<div class="preuves">
<figure><a href="/assets/preuves/cybernews/cybernews-accueil.jpg"><img src="/assets/preuves/cybernews/cybernews-accueil.jpg" alt="Page d'accueil de CyberNews avec le menu des articles par catégorie" width="1280" height="900" loading="lazy"></a><figcaption>Accueil et menu par catégorie</figcaption></figure>
<figure><a href="/assets/preuves/cybernews/cybernews-article.jpg"><img src="/assets/preuves/cybernews/cybernews-article.jpg" alt="Page de détail d'un article : catégorie, auteur, date, lien et PDF" width="1280" height="900" loading="lazy"></a><figcaption>Page de détail d'un article</figcaption></figure>
</div>
