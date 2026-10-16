[English](Sync-and-Data) · **Français**

# Synchro et données

## Un historique partagé

Toutes les données de CorpSR sont un **historique d'écritures** : un SR posé, une session ouverte, un objet donné, une correction, une annulation, les réglages du GM… Rien n'est jamais effacé. Points, SR et attributions sont **recalculés en rejouant l'historique** dans un ordre fixe : chaque membre obtient exactement le même résultat, quel que soit l'ordre d'arrivée des écritures.

## Comment ça circule

- Uniquement par le **canal d'addon de la guilde**, plus des chuchotements entre membres de la guilde pour se rattraper. Pas de site, pas de serveur, rien ne sort du jeu.
- Chaque écriture est envoyée par son auteur au moment où il l'écrit. C'est le jeu qui dit qui l'a envoyée : personne ne peut écrire au nom d'un autre.
- À la connexion, chaque membre envoie un court résumé. Deux membres qui diffèrent comparent leurs semaines et s'envoient ce qui manque.
- **Chaque membre garde une copie complète.** N'importe quel membre connecté peut te redonner ce que tu as manqué : un officier absent ne fait jamais rien perdre.
- `/csr sync` demande tout de suite les dernières données à la guilde.

## Où c'est sauvegardé

- `WTF\Account\<compte>\SavedVariables\CorpSR.lua`, commun aux personnages du compte, rangé par guilde.
- Les vieilles semaines sont résumées pour que le fichier reste petit.

## Droits et confiance

- Les droits sont vérifiés au rejeu de l'historique, avec le grade qu'avait l'auteur à ce moment. Une écriture faite sans le droit reste visible mais refusée.
- **Tout réinitialiser** du GM est aussi une écriture : tout ce qui est plus ancien est ignoré, chez tout le monde.

## La démo est à part

Le mode démo utilise son propre historique simulé. Rien n'est envoyé à la guilde, et quitter la démo te rend tes vraies données intactes.

## Les versions

Quand un membre de la guilde a un CorpSR plus récent que le tien, tu es prévenu dans le chat. Garde toute la guilde sur la même version : une version récente peut comprendre des écritures qu'une ancienne ne comprend pas.
