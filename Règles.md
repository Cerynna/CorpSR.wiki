[English](Rules) · **Français**

# Règles

Valeurs par défaut entre parenthèses ; le GM peut les changer (voir [Réglages et droits](Réglages-et-droits)).

## Les SR

- **2 SR par semaine** au total (de 1 à 10), sur n'importe quel objet de n'importe quel raid. Aucun raid à créer : les objets s'apprennent quand ils tombent, et n'importe qui peut en ajouter.
- **Double SR** : les deux SR sur le même objet (permis par défaut). Il double les points que tu gagnes dessus.
- Les SR se **reposent chaque semaine**. Ils peuvent changer jusqu'au **verrouillage** de la semaine (premier objet de la semaine, ou un officier). Après le verrouillage, tout le monde voit qui a réservé quoi.

## Les catégories de jet

La fourchette du jet donne la catégorie. La priorité est stricte : une meilleure catégorie gagne toujours, quels que soient les chiffres.

| Priorité | Catégorie | Jet | Total |
|---|---|---|---|
| 1 | **SR** | `/roll 110` | jet + tes points sur l'objet |
| 2 | **+1** (spé principale) | `/roll 100` | jet |
| 3 | **+1 DL** (spé principale, a déjà gagné en +1) | `/roll 100` | jet |
| 4 | **+2** (seconde spé) | `/roll 50` | jet |
| 5 | **Transmo** | `/roll 20` | jet |

- Un jet SR demande un SR valable sur l'objet. Sinon il est refusé (« pas de SR dessus », ou « déjà gagné cette semaine »).
- **+1 DL** : dès ton premier gain en **+1** de la semaine (ou de la session, réglage du GM). Les gains en SR, +2 ou Transmo ne comptent pas. Un `/roll 100` compte alors en +1 DL. Les objets d'un boss sont donnés l'un après l'autre : celui qui gagne l'objet 1 en +1 est déjà +1 DL sur l'objet 2.
- **Seul ton premier jet valable compte.** Un deuxième jet est refusé.
- **Égalité** : les ex æquo rejouent, dans leur catégorie seulement.
- **Plusieurs exemplaires** : s'il en tombe N, les N meilleurs gagnent.
- Les jets comptent pour tous les joueurs du raid : **les membres de la guilde et les PU (pickups) suivent exactement les mêmes règles**, SR et points compris. Un PU réserve en chuchotant `!SR` à un officier.

## Les points

- Les points sont **par joueur et par objet**.
- Tu **joues avec les points que tu as déjà** (0 la première fois que l'objet tombe).
- **Une fois l'objet joué**, tous ceux qui l'ont réservé, étaient dans le raid et **ne l'ont pas eu** gagnent **+10 par SR** dessus (+20 en double SR).
- Le **gagnant n'en gagne pas**. S'il l'a eu **avec un SR**, ses points sur cet objet repassent à **0**.
- Ceux qui cliquent **Passer** dans leur fenêtre de jet n'en gagnent pas. Les absents non plus.
- Un drop ne crédite qu'une fois, même avec plusieurs exemplaires.
- **Changer d'objet** garde tes points en réserve : réserve l'objet de nouveau plus tard et ils reviennent.

Exemple : tu mets un double SR sur un objet et tu le perds quatre semaines de suite : 4 × 20 = 80 points. La cinquième fois, tu fais 40 : ton total est 120.

## Un objet gagné consomme ton SR

Si plusieurs boss peuvent faire tomber le même objet, tu ne peux le gagner qu'une fois avec ton SR dans la semaine :

- Dès que tu gagnes l'objet (en SR, +1, +2 ou Transmo), tes SR dessus sont **consommés** jusqu'à la fin de la semaine, double SR compris.
- Quand il retombe, tu ne gagnes plus de points dessus, ton `/roll 110` est refusé (« déjà gagné cette semaine ») et ta fenêtre de jet ne te propose plus SR. Tu peux encore jouer +1, +2 ou Transmo.
- Un objet envoyé en banque de guilde ou au désenchantement ne consomme rien.
- Annuler le gain rend le SR. La semaine suivante, tu peux le réserver de nouveau.

## Personne n'en veut

Le maître du butin choisit : **banque de guilde** ou **désenchantement** (remis au désenchanteur de la session). Il n'y a pas de jet libre : les PU jouent déjà avec les mêmes règles que la guilde.

## Le maître du butin a le dernier mot

Un clic gauche sur un jet choisit ce joueur à la place du classement. L'attribution est inscrite comme choix du distributeur, et tout le monde la voit dans l'historique.
