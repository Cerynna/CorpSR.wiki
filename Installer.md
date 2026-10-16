[English](Installation) · **Français**

# Installer

CorpSR tourne sur le client World of Warcraft Classic **« Forever »** (Interface 16001). Il n'a besoin d'aucun autre addon. [CorpUI](https://github.com/Cerynna/CorpUI) est facultatif : quand il est installé, CorpSR ajoute aussi une page à `/corp`.

## Avec Wago

1. Installe l'[application Wago](https://addons.wago.io/app).
2. Cherche **CorpSR**, ou ouvre [addons.wago.io/addons/corpsr](https://addons.wago.io/addons/corpsr).
3. Installe-le, puis lance le jeu. L'application Wago le tient à jour.

## À la main

1. Télécharge le zip de la dernière version sur [Wago](https://addons.wago.io/addons/corpsr/versions) ou dans les [releases GitHub](https://github.com/Cerynna/CorpSR/releases).
2. Ouvre le zip : il contient un dossier `CorpSR`.
3. Mets ce dossier dans `Interface\AddOns` de ton dossier WoW Classic. Tu dois obtenir `Interface\AddOns\CorpSR\CorpSR.toc`.
4. Relance le jeu (un `/reload` ne suffit pas la première fois).

## Mettre à jour

- Remplace le dossier `CorpSR` par le nouveau, puis `/reload`. Un redémarrage complet n'est utile que si une version ajoute des fichiers ; le journal des versions le dit.
- Quand un membre de la guilde a une version plus récente que la tienne, CorpSR te le signale dans le chat.
- Tes données sont gardées : elles sont dans `WTF\Account\<compte>\SavedVariables\CorpSR.lua`, et la guilde te redonne ce que tu as manqué.

## Vérifier que tout marche

- Un bouton CorpSR apparaît autour de la minicarte. Clic gauche : CorpSR s'ouvre.
- `/csr` ouvre ou ferme la fenêtre.
- Dans la fenêtre **Guilde & Communautés**, un onglet CorpSR apparaît sur le bord droit quand ta guilde est choisie.

Ensuite : [Premiers pas](Premiers-pas).
