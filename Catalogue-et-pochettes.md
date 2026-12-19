[Accueil](https://github.com/asalemo/idle-master-rust/wiki/Accueil) · [English](https://github.com/asalemo/idle-master-rust/wiki/Catalog-and-artwork) · [Version 2.3.1](https://github.com/asalemo/idle-master-rust/releases/tag/v2.3.1)

## Retrouver un jeu

Une fois les badges chargés, ouvrez **Catalogue → Charger tous mes jeux** lorsque la file est arrêtée. Recherchez un nom ou un AppID, puis cliquez sur le jeu pour voir les détails. **Vérifier le badge** interroge Steam sans lancer le jeu.

Le catalogue réunit les badges, les installations détectées sur cet ordinateur et les jeux que Steam renvoie à la demande. Son total peut donc différer de celui du compte. La file, elle, ne contient que les jeux retenus pour récupérer des cartes.

- Choisissez **Installé**, **Non installé** ou **Cartes restantes** dans le menu **Tous**. Utilisez **État du jeu** pour préciser la recherche.
- **0** signifie que Steam ne propose plus de cartes ordinaires pour ce jeu. **—** signifie que le nombre est inconnu. [Pourquoi un jeu manque-t-il dans la file ?](https://github.com/asalemo/idle-master-rust/wiki/Audit-de-la-bibliotheque)
- Cliquez sur **Vérifier les boosters** avant de choisir **Éligible aux boosters**. **Non vérifié** ne suffit pas pour conclure qu’un jeu est exclu.
- **Afficher plus** ajoute les 50 lignes suivantes. La recherche porte déjà sur toute la liste chargée. Les titres privés restent masqués.

## Pourquoi la pochette est-elle différente ?

Dès qu’une image s’affiche, Idle Master s’arrête à cette étape.

1. **Pochette locale** — Steam peut la ranger dans un sous-dossier ou utiliser une version traduite.
2. **Pochette en ligne** — l’application demande l’image verticale à Steam.
3. **Bannière locale** — une image horizontale apparaît en entier pour garder le titre lisible.
4. **Bannière en ligne** — Steam peut encore proposer ce format pour un jeu sans pochette verticale.
5. **Icône locale** — elle reste petite pour éviter de la déformer.

Si aucune image ne se charge, les initiales du jeu prennent le relais. Cela arrive notamment avec les anciennes bêtas. Vous pouvez toujours consulter le badge.

## Si toutes les images manquent

Vérifiez **Réglages → Afficher les pochettes Steam**. Si l’option est désactivée, l’application ne lit pas les images locales et ne demande aucune illustration en ligne. Si elle est activée, les requêtes d’images en ligne transmettent l’AppID à Steam. Le réglage **Cache local des badges** concerne les compteurs, pas les images.
