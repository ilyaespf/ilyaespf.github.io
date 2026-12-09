---
title: Domaine Active Directory et dépannage du déploiement BGInfo
resume: Mise en place d'un domaine Windows Server avec deux contrôleurs, DNS et DHCP, une stratégie de mots de passe par GPO, puis déploiement de BGInfo pour aider le support, avec un dépannage en trois étapes.
categorie: reseau
ordre: 2
contexte: Atelier professionnel (AP) en groupe, cas de la mairie d'Évreux
periode: Septembre 2026
outils: [Windows Server 2022, Active Directory, DNS, DHCP, GPO, BGInfo, repadmin]
competences: [patrimoine, incidents, service]
---
## Objectif

La mairie ouvre une salle de formation et veut gérer ses utilisateurs et ses postes depuis un seul endroit. Nous avons monté un domaine `grp3.local` sur une baie : deux serveurs, deux postes clients, un switch et un routeur relié au réseau de l'école.

## Ce que nous avons réalisé

- **Contrôleur de domaine principal** (SRV3) avec AD DS, DNS et DHCP. Le DNS du serveur pointait vers 8.8.8.8, ce qui empêche l'AD de fonctionner : nous l'avons placé en redirecteur pour que le serveur réponde lui-même pour le domaine.
- **Second contrôleur** (SRV3-DC2) pour que les utilisateurs puissent toujours se connecter si le premier tombe. Réplication vérifiée avec `repadmin /replsummary` : 0 échec.
- **DHCP** : le DHCP du routeur a été coupé pour éviter deux serveurs sur le même réseau, puis une étendue a été créée avec passerelle, DNS et nom de domaine.
- **Unités d'organisation et groupes** calqués sur les services de la mairie, et un compte d'administration à mon nom plutôt que le compte Administrateur partagé, pour savoir qui fait quoi.
- **GPO de mots de passe** : 12 caractères minimum, complexité, historique de 5, verrouillage après 5 essais. Vérifié avec `net accounts`.
- **Intégration d'un poste Windows 11** au domaine, avec changement du mot de passe imposé à la première connexion.
- **BGInfo** déployé par GPO : le nom du poste, l'IP, la passerelle et le DNS s'affichent sur le fond d'écran. Quand un utilisateur appelle le support, le technicien a ces informations d'un coup d'œil.

## Le dépannage

Au premier test, BGInfo ne s'affichait pas sur le poste client. J'ai trouvé trois causes, l'une après l'autre, chacune avec un test :

1. **Le modèle n'était pas sur le partage.** L'option `/silent` cachait l'erreur. En relançant la commande sans elle, BGInfo ouvrait le modèle par défaut : le fichier `template.bgi` n'avait jamais été enregistré sur le serveur.
2. **Les scripts PowerShell étaient bloqués sur le poste.** En lançant le script à la main, Windows indiquait que l'exécution de scripts était désactivée. J'ai remplacé le script par un fichier batch.
3. **Une option inconnue.** BGInfo affichait sa fenêtre d'aide : le script se lançait donc, mais avec une option qu'il ne connaît pas. `/accepteula` n'était pas dans la liste. Je l'ai retirée, puisque `/nolicprompt` accepte déjà la licence.

J'ai aussi mis à 0 le délai des scripts d'ouverture de session (Windows attend 5 minutes par défaut). Après `gpupdate /force` et un redémarrage, BGInfo s'affiche tout seul à chaque connexion.

**Ce que j'en retiens :** une option qui masque les erreurs, comme `/silent`, gêne le dépannage. Je l'enlève pendant les tests et je change une seule chose à la fois.

<div class="preuves">
<figure><a href="/assets/preuves/active-directory/ad-schema.jpg"><img src="/assets/preuves/active-directory/ad-schema.jpg" alt="Schéma de la baie : routeur, switch, deux contrôleurs de domaine et deux postes" width="1400" height="788" loading="lazy"></a><figcaption>Schéma de la baie</figcaption></figure>
<figure><a href="/assets/preuves/active-directory/ad-replication.jpg"><img src="/assets/preuves/active-directory/ad-replication.jpg" alt="repadmin /replsummary : 0 échec sur 5 entre SRV3 et SRV3-DC2" width="1164" height="768" loading="lazy"></a><figcaption>Réplication entre les deux contrôleurs</figcaption></figure>
<figure><a href="/assets/preuves/active-directory/ad-gpo-mots-de-passe.jpg"><img src="/assets/preuves/active-directory/ad-gpo-mots-de-passe.jpg" alt="gpupdate /force puis net accounts avec la nouvelle stratégie de mots de passe" width="1140" height="496" loading="lazy"></a><figcaption>Stratégie de mots de passe appliquée</figcaption></figure>
<figure><a href="/assets/preuves/active-directory/ad-bginfo-erreur.jpg"><img src="/assets/preuves/active-directory/ad-bginfo-erreur.jpg" alt="Fenêtre d'aide de BGInfo qui montre que l'option /accepteula n'existe pas" width="552" height="416" loading="lazy"></a><figcaption>L'option inconnue</figcaption></figure>
<figure><a href="/assets/preuves/active-directory/ad-bginfo.jpg"><img src="/assets/preuves/active-directory/ad-bginfo.jpg" alt="Informations BGInfo affichées sur le fond d'écran" width="597" height="300" loading="lazy"></a><figcaption>BGInfo sur le bureau</figcaption></figure>
</div>
