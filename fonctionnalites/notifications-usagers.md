---
icon: comment-sms
---

# Notifications usagers

## Modification des informations du SMS

Le modèle SMS n’est pas modifiable : le nombre de caractères pour les SMS est limité. Aussi certaines informations comme le nom du motif peut porter atteinte à l’usager. Nous avons donc fait le choix de limiter les informations présentes dans le SMS.

## Envoi des notifications SMS et email aux usagers

Cette fonctionnalité permet d'automatiser les informations de rendez-vous à vos usagers. Elle répond à plusieurs besoins agents et usagers. Elle permet de diminuer l'absentéisme et d'éviter les manipulation de rappel chronophage pour les agents. Elle permet aussi à l'usager de garder une trace des informations du rendez-vous dans son téléphone.

Plusieurs actions déclenchent l'envoi de SMS :

* Une notification de **confirmation** est envoyée immédiatement après la création du rendez-vous. Exception pour le SMS : si l'usager prend rendez-vous en autonomie depuis son compte et que le rendez-vous a lieu dans plus de 48h, il ne reçoit pas de SMS de confirmation (il recevra le SMS de rappel 48h avant). L'email de confirmation est toujours envoyé.
* Une notification de **rappel** est envoyée à l'usager 48h avant le rendez-vous, y compris les dimanches et jours fériés.
* Une notification de **rendez-vous modifié** : l'usager reçoit immédiatement une notification en cas de modification du rendez-vous.
* Une notification de **rendez-vous annulé** : l'usager reçoit immédiatement une notification en cas d'annulation du rendez-vous. Si l'usager est à l'origine de l'annulation, il doit le faire au moins 4 heures avant l'heure prévue du rendez-vous.

## Ajout d'instructions dans les notifications aux usagers

Il est possible d’ajouter des instructions dans les e-mails que recevront les usagers. Ces instructions peuvent être personnalisées motif par motif.

Pour ajouter des instructions dans les e-mails :

* Ouvrir le motif depuis _**Configuration**_ puis _**Motifs de rendez-vous**_
* Dans la section _**Consignes à destination de l’usager**_, cliquer sur _**Modifier la section**_
* Compléter le champ _**Instructions affichées après la prise du RDV**_

Ces informations apparaîtront à trois niveaux :

* Dans le dernier écran de confirmation du parcours usager
* Dans les e-mails de création, de modification et de rappel envoyés à l’usager
* Dans le récapitulatif du rendez-vous accessible depuis le lien _**Infos/Annulation**_ du SMS

## Actions possibles depuis le SMS de l'usager

Chaque usager recevra une notification par SMS et/ou email.

* Le SMS contiendra un lien _**Infos/Annulation**_.
* En cliquant dessus, il accèdera à une page web où il devra saisir les trois premières lettres de son nom de famille.
* S'il les saisit correctement, il verra un récapitulatif de son rendez-vous avec les instructions associées ainsi que les informations de contact de votre organisation.

Un bouton _**Annuler le rendez-vous**_ lui permettra d’annuler sans vous contacter, jusqu’à **4 heures avant** l’heure prévue. Au-delà, il devra vous contacter via les informations de contact disponible dans le récapitulatif de rendez-vous.
