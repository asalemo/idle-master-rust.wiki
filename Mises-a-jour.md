[Accueil](https://github.com/asalemo/idle-master-rust/wiki/Accueil) · [English](https://github.com/asalemo/idle-master-rust/wiki/Updates) · [Télécharger la 2.2.0](https://github.com/asalemo/idle-master-rust/releases/tag/v2.2.0)

## Activer la recherche automatique

**La recherche est automatique si vous l’activez. Le téléchargement demande toujours votre accord.** Si vous utilisez encore la 2.1.0 ou une version antérieure, [installez la 2.2.0 manuellement](https://github.com/asalemo/idle-master-rust/wiki/Installer) une première fois. Les étapes suivantes s’appliquent aussi aux versions portables.

1. Cliquez sur la roue dentée et ouvrez **Réglages → Mises à jour**.
2. Activez **Rechercher automatiquement les mises à jour**. Cette option est désactivée par défaut.
3. Pour vérifier tout de suite, cliquez sur **Vérifier maintenant**. Vous pouvez aussi utiliser ce bouton sans activer la recherche automatique.

Une fois l’option activée, Idle Master interroge GitHub une fois par ouverture, après la première lecture réussie des badges. Sans lecture réussie, utilisez le bouton manuel. La vérification ne transmet aucune donnée Steam à GitHub. Seules les versions stables plus récentes pour votre système sont proposées.

## Installer sans interrompre la file

1. Quand une version est disponible, ouvrez **Réglages → Mises à jour**. Cliquez sur **Télécharger** à côté du numéro de version, puis confirmez. La file continue pendant le téléchargement.
2. Attendez le message **Mise à jour prête**. L’application vérifie la signature Ed25519 du manifeste puis l’empreinte SHA-256 du paquet. Si la vérification échoue, elle conserve la version actuelle.
3. Une fois la file terminée, quittez complètement Idle Master. Si vous avez réduit l’application dans la zone de notification, choisissez **Quitter** dans le menu de son icône. La réduire ne suffit pas.
4. Rouvrez **le même raccourci**. Dans **Réglages**, le numéro de version permet de vérifier quelle version a démarré.

Conservez l’installation initiale ou le dossier portable extrait. Il sert de point d’entrée. Les paquets de mise à jour sont stockés dans `.idle-master-updates` sous votre dossier personnel. La mise à jour conserve les préférences et la session mémorisée. Steam peut toutefois demander une nouvelle connexion.

## Quand la version précédente revient-elle ?

Le lanceur attend que l’interface démarre et que l’application confirme la présence du moteur et de la bibliothèque Steam fournis avec le paquet.

| Situation | Comportement |
|---|---|
| Le paquet est endommagé ou la nouvelle version échoue avant la confirmation du démarrage | Le lanceur essaie la dernière version validée, puis l’installation initiale si nécessaire. |
| Aucune confirmation après 60 secondes | Le lanceur laisse le processus ouvert et écarte cette version pour le prochain démarrage. Quittez normalement si possible, puis rouvrez le raccourci. |
| Le démarrage a été confirmé, puis un problème apparaît pendant l’utilisation | Le retour automatique ne couvre pas ce cas. Consultez [Diagnostics](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics-FR). |

**Exemple.** Vous installez la 2.2.0 manuellement. Si la première mise à jour intégrée échoue au démarrage, le lanceur peut rouvrir la 2.2.0. Il ne revient pas automatiquement à une ancienne 2.1.0 installée séparément.

Il n’y a pas de bouton pour choisir une ancienne version. Le retour arrière concerne les fichiers du programme. Il ne restaure ni les anciens réglages ni la progression de la file. Pour conserver une sélection interrompue, consultez [la reprise de la file](https://github.com/asalemo/idle-master-rust/wiki/Rotation-FR).
