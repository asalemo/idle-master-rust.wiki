[Accueil](https://github.com/asalemo/idle-master-rust/wiki/Accueil) · [English](https://github.com/asalemo/idle-master-rust/wiki/Sign-in)

# Connexion et confidentialité

## Tester un jeu avec Steam

- Utilisez le même compte dans le client Steam et dans Idle Master. Pour isoler ce test uniquement, fermez les autres jeux si possible. La roue dentée permet de changer de langue et de désactiver les images Steam avant la connexion. Quand elles sont activées, le serveur d’images Steam reçoit les AppID affichés.
- **QR code Steam** — cliquez sur **Se connecter à Steam**, scannez le QR de la fenêtre officielle dans Steam Guard et vérifiez la demande sur votre téléphone. Laissez la fenêtre ouverte et cliquez sur **Utiliser cette connexion** dans les trois minutes. **Arrêter** annule la demande.
- **Saisie manuelle** — le cookie `sessionid` ne suffit pas. Préférez le QR code. En saisie manuelle, utilisez uniquement votre propre valeur `steamLoginSecure` dans le champ masqué puis **Lire les badges**. Ne communiquez jamais cette valeur, un QR ou un mot de passe. **Session mémorisée** réutilise le coffre Rust. La source C# est facultative sous Windows.
- Lire les badges ne lance aucun jeu. Sur le badge Steam du jeu choisi, relevez les cartes restant à obtenir. Comparez au chiffre de la fiche. Choisissez **Sélectionner ce jeu seul**, vérifiez qu’il reste un seul jeu sélectionné, puis **Démarrer**. L’activité peut être visible dans Steam et compter comme du temps de jeu. **Arrêter** termine le passage. Une requête déjà partie peut prendre jusqu’à 20 secondes.
- Une baisse du compteur est une estimation. Vérifiez la réception dans l’inventaire Steam. Un délai de 3 minutes teste la rotation, sans prédire les gains. Steam décide de l’attribution des cartes.

## Sessions et compteurs

1. Vérifiez le mode proposé avant de cliquer sur **Lire les badges**. Windows propose la session Rust si son fichier existe, ou **C# 1.12** si elle est la seule disponible. Celle-ci reste en lecture seule. Sur macOS et Linux, une préférence indique que vous avez déjà utilisé la session mémorisée. Le coffre reste fermé au démarrage sauf si vous activez la lecture des badges ou la reprise de la file à l’ouverture.
2. Steam vérifie la session choisie à la lecture. Si elle est absente ou refusée, sélectionnez une autre source, le QR code ou la saisie manuelle. L’application ne change jamais de source en cas d’erreur. Le bouton **Arrêter** interrompt la lecture.
3. Après la liste, la barre de progression indique les contrôles individuels. L’application espace les requêtes et vérifie automatiquement jusqu’à 24 compteurs incomplets de jeux non privés. Dans **Diagnostics**, consultez les compteurs confirmés, ceux encore inconnus et les vérifications différées. **Vérifier les compteurs** effectue une passe complète.
4. Seuls les nombres confirmés entrent dans le total. Un zéro écarte le jeu. Un compteur illisible reste inconnu. Au démarrage, seuls les compteurs manquants de la sélection sont revérifiés avant la mise en file.

## Confidentialité, reprise et erreurs

Pour ouvrir directement la bibliothèque, choisissez **Session mémorisée**, cochez **Lire mes badges à l’ouverture** puis cliquez sur **Lire les badges**. Cette option se trouve aussi dans **Réglages** et ne lance aucun jeu. La reprise automatique de la file inclut déjà cette lecture. Si vous avez collé un `sessionid` seul, **Utiliser la session mémorisée** efface la saisie et vérifie la session Rust disponible. Si Steam la refuse, reconnectez-vous par QR code.

**Mémoriser sur cet appareil** est facultatif. Pour une nouvelle connexion, attendez la fin de la lecture et vérifiez dans **Diagnostics** que la session a été mémorisée. Au prochain accès, **Session mémorisée acceptée par Steam** confirme sa réutilisation. Sans cette option, changer de session ou fermer l’application efface la session temporaire. Avec cette option, la session validée est protégée par le système. **Réglages → Oublier la session** demande confirmation puis supprime la session Rust et sa file locale. Cela ne révoque pas la session chez Steam. Les diagnostics sont en mémoire et ne contiennent aucun secret. Les préférences sont locales.

**Conserver la file en cas d’interruption** est désactivé par défaut et nécessite une session mémorisée. Activez cette option, démarrez, sautez un jeu, puis arrêtez pendant le second. Relisez la liste dans le même mode. **Restaurer la file** charge la sélection pour vérification. En mode manuel, **Reprendre** démarre le passage. Les compteurs de temps et les statistiques redémarrent à zéro.

En mode réel, le coffre contient le numéro de compte, la date et les AppID restants. La reprise est possible pendant 24 h après la dernière transition. L’expiration interdit la reprise sans effacement immédiat. Un nouveau passage remplace la sauvegarde. Terminer la file, désactiver la reprise ou choisir **Effacer la file sauvegardée** la supprime. La reprise est indisponible en session temporaire et avec la source C#.

Si un autre jeu est détecté, la pause automatique peut suspendre le passage. La durée de la pause ne compte pas pour la rotation. À la reprise, le délai continue si le compteur est inchangé. Un changement du compteur relance le délai complet. **Diagnostics → Vérifier les compteurs** permet de contrôler les badges non résolus. Si la confidentialité ne peut pas être vérifiée ou si la session a expiré, le passage s’arrête. Vérifiez la connexion, puis relisez les badges. La reprise automatique nécessite votre accord préalable.

[Installation et langue](https://github.com/asalemo/idle-master-rust/wiki/Installer) · [Tester les cartes et la rotation](https://github.com/asalemo/idle-master-rust/wiki/Rotation-FR) · [Comprendre un blocage](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics-FR)
