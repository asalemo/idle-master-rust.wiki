[Accueil](https://github.com/asalemo/idle-master-rust/wiki/Accueil) · [English](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics)

# Comprendre un blocage

**2.3.1 · [Catalogue et pochettes](https://github.com/asalemo/idle-master-rust/wiki/Catalogue-et-pochettes)** — Retrouver un jeu et comprendre pourquoi une icône remplace parfois la pochette.

**[Mises à jour et retour arrière](https://github.com/asalemo/idle-master-rust/wiki/Mises-a-jour)** — Activer la recherche automatique et savoir quelle version démarre en cas d’échec.

**[Mes jeux Steam](https://github.com/asalemo/idle-master-rust/wiki/Audit-de-la-bibliotheque)** — Rechercher un jeu par AppID et comprendre pourquoi il est exclu de la file.

## Diagnostic sans connexion

Choisissez **Diagnostics** sur l’écran de connexion. L’application contrôle les fichiers installés, la lecture de l’index de la bibliothèque Steam et le nombre de jeux actifs détectés localement. Elle affiche le délai de rotation. **Actualiser** relance ces vérifications. Aucune connexion au compte, ouverture du coffre ou mise en jeu n’est nécessaire. « Non vérifié » signifie que l’information manque.

**Jeux en arrière-plan.** Par défaut, Idle Master poursuit la file avec un avertissement et ignore les jeux déjà en cours. Un seul jeu est géré à la fois. Si vous avez choisi la pause automatique, **Continuer quand même** désactive cette option. Le délai initial est de **1 h** sans changement. Vos réglages précédents sont conservés. Une rotation plus courte fait avancer la file plus vite sans accélérer les gains.

**Suivi par Steam** signifie que le client local détecte le jeu. La barre du bas affiche le temps écoulé entre les lectures. **Diagnostics** indique les changements de suivi. Une perte de suivi local ne suffit pas à conclure que le jeu est arrêté. Vérifiez le badge et l’inventaire. Une fois le compteur à zéro, rejouer ne renouvelle généralement pas le quota. Les [boosters Steam](https://steamcommunity.com/tradingcards/faq/?l=french) sont distribués aléatoirement aux comptes éligibles.

## Que vérifier ensuite ?

- **Session refusée** — reconnectez-vous par QR code. Ne partagez aucun cookie.
- **Compteur inconnu** — ouvrez Diagnostics et cliquez sur Vérifier les compteurs. Une valeur inconnue ne vaut pas zéro.
- **Délai atteint** — consultez le dernier changement et le titre suivant. Une rotation ne prouve aucune réception de carte.

[Installation et langue](https://github.com/asalemo/idle-master-rust/wiki/Installer) · [Connexion et confidentialité](https://github.com/asalemo/idle-master-rust/wiki/Connexion) · [Tester les cartes et la rotation](https://github.com/asalemo/idle-master-rust/wiki/Rotation-FR)
