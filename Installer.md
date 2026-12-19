[Accueil](https://github.com/asalemo/idle-master-rust/wiki/Accueil) · [English](https://github.com/asalemo/idle-master-rust/wiki/Install)

# Installation et langue

## Installation

Sur la [page de la version 2.2.0](https://github.com/asalemo/idle-master-rust/releases/tag/v2.2.0), choisissez le paquet adapté à votre système. Comparez son empreinte au fichier `SHA256SUMS.txt` avec `Get-FileHash` sous Windows, `shasum -a 256` sous macOS ou `sha256sum` sous Linux. Le manifeste de mise à jour est signé avec Ed25519. Le paquet Windows ne porte pas de signature Authenticode et l’application macOS n’est pas notariée. Suivez les règles de sécurité de votre système.

**Installation classique**

- Sous Windows x64, le MSI installe l’application dans votre profil et ajoute **Idle Master Rust** au menu Démarrer. Vos raccourcis du bureau restent en place. WebView2 doit être présent.
- Sur Mac Apple Silicon, ouvrez le DMG et glissez **Idle Master.app** dans **Applications**. Cette version n’a pas été notariée par Apple. Respectez les alertes du système.
- Sous Ubuntu 24.04 x64, ouvrez le DEB dans le gestionnaire de logiciels. Cherchez **Idle Master Rust** dans le menu des applications.

**Version portable**

Extrayez le ZIP ou le fichier tar.gz dans un nouveau dossier.

- **Windows x64** — ouvrez `idle-master-desktop.exe` avec WebView2 installé. Gardez le moteur et `steam_api64.dll` à côté.
- **macOS Apple Silicon** — ouvrez `Idle Master.app`. La signature locale ne remplace pas la notarisation Apple. Si la politique du système bloque l’application, utilisez une compilation locale de confiance.
- **Linux x64** — extrayez avec `tar -xzf` pour conserver les droits d’exécution. Dans une session graphique avec WebKitGTK 4.1, lancez `./idle-master-desktop` depuis le dossier extrait. Laissez le moteur et `libsteam_api.so` dans ce dossier.

En cas d’installation incomplète, extrayez à nouveau tous les fichiers ensemble et choisissez **Vérifier les fichiers**. Le contrôle vérifie la présence et la taille non nulle du moteur et de la bibliothèque Steamworks.

**AppImage Linux x64.** Utilisez GTK 3, WebKitGTK 4.1, D-Bus et OpenSSL 3 sur le système hôte. Le coffre facultatif nécessite Secret Service. Après vérification du fichier, exécutez `chmod +x IdleMaster-2.2.0-linux-x64.AppImage` puis `./IdleMaster-2.2.0-linux-x64.AppImage`. Sans FUSE, ajoutez `--appimage-extract-and-run`. Ajoutez ensuite `--self-test` pour contrôler les bibliothèques et le moteur hors ligne sans ouvrir Steam. Les contrôles Debian 12 et Fedora 44 utilisent cette dernière commande.

## Langue, affichage et mises à jour

La roue dentée donne accès à dix langues. Le choix s’applique immédiatement. Au-delà de 100 jeux, les flèches permettent de changer de page. La recherche, la sélection des résultats et les totaux portent sur toute la liste. Un clic sur le jeu actif dans la barre du bas affiche sa page.

Dans **Réglages → Mises à jour**, choisissez **Vérifier maintenant**. La vérification automatique est désactivée par défaut. Si vous l’activez, elle interroge GitHub une fois par ouverture, après la première lecture réussie des badges, sans transmettre vos données Steam. Seules les versions Rust stables pour votre système sont proposées. Choisissez **Télécharger** et confirmez. Quittez quand la mise à jour est prête, puis rouvrez le même raccourci. Consultez le guide [Mises à jour et retour arrière](https://github.com/asalemo/idle-master-rust/wiki/Mises-a-jour). Les préversions sont disponibles sur [GitHub](https://github.com/asalemo/idle-master-rust/releases).

[Connexion et confidentialité](https://github.com/asalemo/idle-master-rust/wiki/Connexion) · [Tester les cartes et la rotation](https://github.com/asalemo/idle-master-rust/wiki/Rotation-FR) · [Comprendre un blocage](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics-FR)
