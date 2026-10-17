[English](FAQ) · **Français**

# Questions fréquentes

**Pourquoi faut-il cliquer pour annoncer ? CorpSR ne peut pas écrire seul dans le chat de raid ?**
Non. Sur ce client, le jeu interdit à un addon d'écrire seul dans le chat ou d'envoyer un MP. CorpSR prépare le texte et le met sur un bouton : ton clic l'envoie, exactement comme si tu l'avais tapé. C'est pour ça qu'il n'y a pas de mode automatique.

**Les boutons d'annonce ou de MP ont disparu.**
Ils sont cachés en combat (le jeu ne permet pas d'y toucher à ce moment-là). Ils reviennent à la fin du combat.

**Les PU peuvent-ils réserver sans l'addon ?**
Oui : c'est à ça que sert `!SR`. Ils chuchotent `!SR [objet] [objet]` à un officier qui a le droit Session, puis suivent exactement les mêmes règles que la guilde (points, tous les types de jet).

**Mon `!SR` en MP n'a pas été pris en compte.**
En instance, le texte des MP peut être caché aux addons. Envoie-le avant d'entrer. Vérifie aussi que l'officier a le droit Session et que la semaine n'est pas encore verrouillée.

**Mon `/roll 110` a été refusé.**
La fenêtre d'attribution dit pourquoi : pas de SR sur cet objet, déjà gagné cette semaine, pas dans le raid, mauvaise fourchette, deuxième jet, ou trop tard (plus de 2 secondes après la fin).

**Je ne peux plus changer mes SR.**
La semaine est verrouillée (premier objet de la semaine, ou un officier l'a verrouillée). Les SR rouvrent avec la réinitialisation hebdomadaire.

**Je n'ai pas les points que j'attendais.**
Les points viennent **après** le jet, seulement pour ceux qui ont réservé l'objet, étaient dans le raid et ne l'ont pas eu. Cliquer Passer, être absent ou gagner l'objet ne rapporte rien. L'onglet Historique montre chaque changement de points (infobulle de chaque ligne). Un officier qui a le droit Corriger peut rectifier.

**Un objet manque dans la liste.**
Glisse-le depuis tes sacs sur **+ Objet** dans Mes SR, ou tape son numéro d'objet. Il est ajouté pour toute la guilde.

**La fenêtre d'attribution ne s'est pas ouverte au butin du boss.**
Elle s'ouvre chez le maître du butin (ou le chef de raid en butin de groupe) s'il a le droit Attribuer et si le butin contient un épique, un objet connu ou un objet réservé. Sinon : `/csr attrib`, ou clic droit sur le bouton de la minicarte.

**Deux officiers ne voient pas les mêmes points.**
Attends un instant ou tape `/csr sync` : la guilde se rattrape. Vérifie que les deux ont la même version.

**Où est passé le bouton de la minicarte ?**
`/csr minimap` le remet.

**Je peux tout essayer sans déranger ma guilde ?**
Oui : `/csr demo`. Rien n'est envoyé à la guilde.

Autre chose ? Ouvre une [issue sur GitHub](https://github.com/Cerynna/CorpSR/issues).
