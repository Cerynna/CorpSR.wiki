[English](Points-and-History) · **Français**

# Points et historique

## L'onglet Points

![Points](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Points.png)

- Les points de tout le monde, une ligne par joueur et par objet.
- Filtre par raid, recherche par joueur ou par objet, tri en cliquant sur l'en-tête d'une colonne (un second clic inverse l'ordre). Tes lignes sont mises en avant.
- **en cours** : l'objet est dans les SR du joueur cette semaine. **réserve** : points gardés des semaines d'avant.
- **Clic droit** sur une ligne (droit Corriger) : corriger les points, en plus ou en moins, avec une **raison obligatoire**. La correction est inscrite à l'historique.

## L'onglet Historique

![Historique](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Historique.png)

- Toutes les écritures, la plus récente en haut : date, auteur, ce qui a été fait et son état (annulée, ou refusée et pourquoi).
- Filtres : type, semaine, recherche (joueur, objet, raison). L'infobulle d'une ligne montre son effet sur les points.
- **Clic droit** sur une ligne (droit Annuler) : l'annuler, avec une **raison obligatoire**. Points, SR et attributions sont recalculés comme si elle n'avait jamais eu lieu. **Annuler une annulation** rétablit l'écriture.
- Rien n'est jamais effacé : une erreur se répare par une nouvelle écriture (correction ou annulation), et l'historique reste complet.

## Pourquoi une écriture peut être refusée

Chaque membre rejoue le même historique et obtient le même résultat. Une écriture qui enfreint une règle est gardée mais marquée refusée, avec sa raison :

| Raison | Ce que ça veut dire |
|---|---|
| pas le droit | le grade de son auteur n'avait pas le droit à ce moment-là |
| après le verrouillage | SR changés après le verrouillage de la semaine |
| trop de SR / double SR interdit | les limites du GM |
| session fermée / session inconnue | la session était fermée ou supprimée |
| écriture introuvable | annule quelque chose qui n'existe pas |

## Les corrections en pratique

- Un bonus oublié, un joueur présent mais pas crédité : onglet **Points**, clic droit, `+10` avec la raison.
- Un mauvais gagnant : onglet **Historique**, clic droit sur l'attribution, annule-la avec la raison, puis redonne l'objet depuis la fenêtre d'attribution.
- Toute une session à défaire : onglet **Session**, **Supprimer** (annule ses attributions et rend leurs points ; se rattrape depuis l'historique).
