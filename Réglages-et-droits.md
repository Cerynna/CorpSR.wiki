[English](Settings-and-Rights) · **Français**

# Réglages et droits

Tout le monde peut ouvrir l'onglet **Réglages** et voir les valeurs ; **seul le GM** les change. Le GM a toujours tous les droits.

![Réglages](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Reglages.png)

## Les valeurs

| Réglage | Par défaut | Remarques |
|---|---|---|
| Points par SR | 10 | gagnés sur un objet réservé qu'on n'a pas eu |
| SR par semaine | 2 | de 1 à 10 ; Mes SR montre une case par SR |
| Double SR | oui | les deux SR sur le même objet |
| « Déjà loot » vaut pour | la semaine | ou la session : combien de temps un gain en +1 fait passer en +1 DL |
| Jet SR | `/roll 110` | |
| Jet +1 / +1 DL | `/roll 100` | |
| Jet +2 | `/roll 50` | |
| Jet Transmo | `/roll 20` | |

- **−** et **+** changent une valeur d'une unité, **Maj** de 10. Deux catégories ne peuvent pas avoir la même fourchette.
- Les changements restent chez toi jusqu'à **Publier** : ils partent alors à toute la guilde. **Annuler les changements** les abandonne.

## Les droits par grade

Une colonne par droit, une ligne par grade de la guilde. Clique une case pour donner ou retirer un droit, puis **Publier**. Survole l'en-tête d'une colonne pour sa description.

| Droit | Permet de |
|---|---|
| **Session** | ouvrir, verrouiller, fermer, rouvrir, renommer ou supprimer une session ; inscrire les SR d'un joueur (PU ou membre) qui chuchote `!SR` |
| **Attribuer** | lancer un objet, lire les jets, valider le gagnant, l'envoyer en banque ou au désenchantement |
| **Corriger** | corriger les points d'un joueur sur un objet, avec une raison obligatoire |
| **Annuler** | annuler une ligne de l'historique, avec une raison obligatoire |
| **Objets** | retirer un objet des objets connus (tout le monde peut en ajouter) |

Poser ses propres SR ne demande aucun droit. Les droits sont vérifiés avec le grade qu'avait l'auteur au moment de l'écriture.

## Les objets connus (onglet Objets)

![Objets connus](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Raids.png)

- Tous les objets que la guilde peut réserver, avec leur origine (l'instance de raid où ils ont été vus, ou « Ajout à la main »).
- Les objets s'apprennent quand ils tombent (butin ouvert, jets de butin de groupe). N'importe qui peut en ajouter en le glissant ou en tapant son numéro, ici ou dans Mes SR.
- **Clic droit** sur un objet (droit Objets) pour le retirer. Les points dessus restent.

### Avec Dungeon Journal

Si un officier qui a le droit Objets a l'addon [Dungeon Journal](https://www.curseforge.com/wow/addons/dungeonjournal) (d'Exehn), le butin de tous les raids qu'il connaît (Barrow Deeps, Sommet d'Hyjal, Repaire d'Onyxia…) s'ajoute **tout seul à sa connexion**, boss par boss.

- Tout le monde voit ces objets, même les membres qui n'ont pas Dungeon Journal : on peut les réserver avant qu'ils soient tombés une seule fois.
- La colonne d'origine montre « Raid · Boss ». Le butin des trash est rangé sous « Trash du raid ».
- S'il manque quelque chose, un bouton **Journal +N** lance l'import à la demande.
- Un objet retiré à la main, ou un raid retiré des listes, n'est jamais remis.
- Seuls les objets épiques (ou mieux) sont importés. CorpSR lit seulement les données de Dungeon Journal : rien n'en est copié dans CorpSR.

## Tout réinitialiser

**Tout réinitialiser** (GM seulement, taper `RESET` pour confirmer) repart de zéro pour toute la guilde : points, SR, sessions, historique, objets, réglages et droits. Les membres connectés effacent tout de suite, les autres à leur connexion. Toute écriture d'avant la réinitialisation est ensuite refusée partout. **Impossible à annuler.**
