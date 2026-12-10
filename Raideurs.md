[English](Raiders) · **Français**

# Pour les raideurs

## Réserver tes objets (Mes SR)

![Mes SR](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/MesSR.png)

- En haut, **Mes SR** montre une case par SR permis cette semaine (2 par défaut ; le GM peut aller jusqu'à 10), et l'état de la semaine : ouverte, ou verrouillée depuis quand.
- La liste montre tous les objets connus : leur origine, combien de SR tu as mis dessus, tes points dessus, et **en cours** (dans tes SR de la semaine) ou **réserve** (points gardés des semaines d'avant).
- **Clic** sur un objet pour le réserver. **Reclic** pour un double SR (si le GM le permet). **Clic droit** pour retirer un SR. Un clic sur une case en haut la vide.
- La liste des raids donne aussi les **boss** de chaque raid (quand le raid vient de Dungeon Journal) : choisis un boss pour ne voir que son butin. Chaque ligne montre le boss, et la recherche trouve aussi les noms de boss.
- Un objet manque ? Glisse-le depuis tes sacs sur **+ Objet**, ou tape son numéro d'objet. Il rejoint les objets connus de toute la guilde.
- Tes SR se **reposent chaque semaine**. Tes points restent.
- Une fois la semaine **verrouillée**, plus personne ne change ses SR jusqu'à la réinitialisation hebdomadaire, et tout le monde voit qui a réservé quoi.

## Quand un objet tombe

Quand le maître du butin lance un objet, ta **fenêtre de jet** s'ouvre (si tu as CorpSR) :

<p align="center"><img src="https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Raideur.png" width="450" alt="Fenêtre de jet"></p>

- L'objet, **tes points** dessus et **tes SR** dessus.
- Un bouton par jet possible : **SR 110** (seulement si tu as un SR valable dessus), **+1 100** (ou **+1 DL** si tu as déjà gagné un objet en +1), **+2 50**, **Transmo 20**. Un clic fait le bon `/roll` pour toi.
- **Passer** : prévient le maître du butin que tu n'en veux pas. Tu ne gagnes pas de points sur cet objet.
- Une barre montre le temps restant : verte, puis or, puis rouge dans les 5 dernières secondes. Un jet jusqu'à 2 secondes après la fin compte encore ; plus tard, il est refusé « trop tard ».
- **Seul ton premier jet valable compte.** Tu peux aussi taper `/roll 110` (ou 100, 50, 20) toi-même.

Sans CorpSR, joue simplement dans le chat : le CorpSR du maître du butin le lit.

## Tes points

- Tu joues avec les points que tu as déjà sur l'objet (0 la première fois).
- Si tu avais réservé l'objet, étais dans le raid et ne l'as pas eu, tu gagnes **+10 par SR** dessus (+20 en double SR) une fois l'objet joué.
- Si tu le gagnes avec ton SR, tes points dessus repassent à 0.
- Si tu changes d'objet, tes points attendent en réserve. Réserve-le de nouveau plus tard et tu les retrouves.

Tous les détails : [Règles](Règles). Les points de tout le monde : [Points et historique](Points-et-historique).

## PU et joueurs sans l'addon : `!SR`

`!SR` est fait pour les **PU (pickups)** : ils réservent sans rien installer, puis suivent exactement les mêmes règles que la guilde (SR, points, tous les types de jet). Un membre de la guilde sans l'addon peut s'en servir aussi.

Chuchote à un officier qui a le droit Session :

```
!SR [Lien objet 1] [Lien objet 2]
```

- Les liens d'objets collés ou séparés par des espaces marchent tous les deux, les numéros d'objets aussi (`!SR 16800 16805`).
- `!SR` seul te redonne tes SR de la semaine.
- Le CorpSR de l'officier les inscrit avec les mêmes règles (nombre de SR, double SR, verrouillage) et prépare une réponse, que l'officier envoie d'un clic.
- En instance, le texte des MP peut être caché aux addons : envoie ton `!SR` **avant** d'entrer.
