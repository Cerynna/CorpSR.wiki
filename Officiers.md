[English](Officers) · **Français**

# Mener une session de raid

Pour les officiers qui ont le droit **Session** et le maître du butin qui a le droit **Attribuer** (voir [Réglages et droits](Réglages-et-droits)). Rien ne part tout seul : chaque étape est un clic, pour que chaque annonce arrive dans le chat de raid.

## 1. Ouvrir une session

Onglet **Session** → **Nouvelle session**. Une session peut couvrir plusieurs raids dans la même session.

![Session](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Session.png)

- À gauche, les sessions (la plus récente en haut). À droite, pour celle choisie : qui l'a ouverte, son état, les SR de la semaine (ceux des autres seulement après le verrouillage), qui a CorpSR, et les points gagnés pendant la session.
- **Verrouiller** : fige les SR de tout le monde pour la semaine (confirmation demandée). Lancer le premier objet le fait pour toi.
- **Fermer** en fin de session. Une session fermée peut être **rouverte**, **renommée** ou **supprimée**. La suppression annule ses attributions et rend les points (il faut aussi le droit Annuler s'il y a des attributions), et se rattrape depuis l'historique.
- La liste des membres est indicative : clic droit pour marquer quelqu'un présent ou absent, **Ajouter les arrivants** marque les membres de la guilde de ton groupe qui ne le sont pas encore. Les points n'en dépendent pas : ils vont à ceux qui sont dans le raid quand l'objet est joué.

## 2. Ramasser le butin du boss

Le maître du butin (ou le chef de raid en butin de groupe) ouvre le butin du boss : la **fenêtre d'attribution** s'ouvre toute seule quand le butin contient quelque chose qui en vaut la peine. Tu peux aussi l'ouvrir avec `/csr attrib`, un clic droit sur le bouton de la minicarte ou l'onglet **Attribution**.

La façon conseillée : le maître du butin prend **tout** le butin du boss dans ses sacs, puis le distribue objet par objet. **Alt + clic gauche** sur un objet de tes sacs (sacs du jeu ou de CorpUI) le met dans la fenêtre d'attribution ; la fenêtre s'ouvre si elle était fermée.

![Fenêtre d'attribution](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Attribution.png)

## 3. Lancer un objet

- **Choisis l'objet** : clique une des icônes du butin (en haut à droite), glisse un objet de tes sacs sur la case de l'objet, ou tape son numéro. `×1` : nombre d'exemplaires (clic gauche +1, clic droit −1).
- **Durée des jets** : le champ en haut, en secondes (5 à 120, 15 par défaut). Il vaut pour chaque objet et pour celui en cours ; la barre des raideurs le suit.
- **Lancer** : ton clic annonce l'objet dans le chat de raid (`/rw` si tu es chef ou assistant, `/ra` sinon, `/p` en groupe), avec les fourchettes et le temps, puis lance les jets.
- Le premier objet de la semaine verrouille les SR.

## 4. Lire les jets

- Les membres de la guilde et les PU (pickups) jouent avec exactement les mêmes règles : un PU qui a réservé l'objet en chuchotant `!SR` joue SR avec ses points.
- Les jets arrivent en direct, lus dans le chat. Ils sont classés par catégorie (SR > +1 > +1 DL > +2 > Transmo), puis par total. Le total SR = jet + points.
- Les jets refusés affichent leur raison : mauvaise fourchette, pas de SR dessus, déjà gagné cette semaine, pas dans le raid, trop tard, deuxième jet…
- Ceux qui cliquent **Passer** s'affichent « passe ».
- **Clic gauche** sur un jet : ce joueur devient le gagnant à la place du classement (re-clic : annuler). C'est inscrit comme choix du distributeur.
- **Clic droit** sur un jet : le retire.
- Le chat n'a pas pu être lu ? Saisis un jet à la main en bas : joueur, catégorie, valeur, puis **Saisir**.
- À la fin du temps, la fenêtre affiche « temps écoulé : valide à la main ».

## 5. Valider

- **Valider** : ton clic annonce le ou les gagnants dans le chat de raid et inscrit l'attribution. S'il est tombé N exemplaires, les N meilleurs gagnent.
- **Relancer ex æquo** : en cas d'égalité, ton clic l'annonce et seuls les ex æquo rejouent, dans leur catégorie.
- **Annoncer** : renvoie le texte du moment.
- **Personne** : personne n'en veut. Choisis alors **Banque de guilde** ou **Désenchanté**.
- **Annuler** : arrête l'objet sans le donner.
- Les raideurs qui ont CorpSR voient aussi le gagnant dans leur chat.

## 6. Remettre les objets

Chaque objet validé est gardé en mémoire dans l'onglet **À remettre** de la fenêtre d'attribution (sauvegardé d'une session à l'autre).

![À remettre](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/fr/Remise.png)

- CorpSR tente aussitôt d'**ouvrir un échange** avec le gagnant. Quand l'échange s'ouvre, l'objet s'y pose tout seul ; il est marqué remis quand l'échange est conclu.
- Échange impossible (trop loin, en combat, un échange déjà ouvert…) ? Un bouton **MP à …** est prêt : ton clic l'envoie. Un gagnant qui a CorpSR est aussi prévenu tout de suite.
- **Désenchanteur** : choisis la personne du raid qui désenchante pour la session. Les objets envoyés au **désenchantement** lui sont remis de la même façon.
- Boutons : **Échanger**, **Remis**, **Retirer**, **Effacer les remis**.

## Bon à savoir

- Le jeu interdit à un addon d'écrire seul dans le chat ou d'envoyer un MP : annonces et MP sont des boutons, ton clic envoie le texte. Ces boutons sont cachés en combat.
- Une erreur ? Toute attribution s'annule depuis l'onglet **Historique** (droit Annuler), avec une raison. Voir [Points et historique](Points-et-historique).
