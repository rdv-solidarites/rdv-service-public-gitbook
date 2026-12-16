---
icon: arrows-rotate
---

# Synchronisation agenda

### **Comment synchroniser les rendez-vous avec mon agenda ?**

Cette fonctionnalité permet d’envoyer les informations des rendez-vous planifiés dans un agenda extérieur à RDV Service Public. Elle répond au besoin de faire afficher les rendez-vous planifiés dans un agenda du quotidien, souvent utilisé dans les administrations pour gérer leur quotidien métier en dehors des rendez-vous (réunion d’équipe, etc.)

#### Notes générales

RDV Service Public propose différents mécanismes de synchronisation. Voici quelques remarques importantes valables pour tous les mécanismes :

* Pour protéger les données personnelles de vos usagers, les événements envoyés à votre logiciel de calendrier externe ne contiennent par défaut que le motif, l’adresse du rendez-vous et un lien vers les détails dans RDV Service Public. Seule la synchronisation CalDAV permet, si vous le choisissez, d’y inclure les données personnelles liées au rendez-vous ;
* Nous synchronisons les créations, changements et annulations depuis RDV Service Public vers les logiciels de calendrier externes. Si vous supprimez un RDV depuis votre logiciel de calendrier externe, cela ne sera pas répercuté dans RDV Service Public et l’usager n’en sera pas averti. Avec la synchronisation CalDAV, les événements de votre agenda externe rendent en plus les créneaux correspondants indisponibles dans RDV Service Public.

#### **Synchronisation par e-mail**

Cette synchronisation envoie un e-mail pour chaque création, modification ou annulation de RDV.

Chaque e-mail contient une pièce jointe au format ICS, un format largement supporté. Votre logiciel de calendrier externe reconnaîtra ces e-mails et mettra automatiquement à jour les événements dans votre calendrier. Certains logiciels de calendrier demandent « d’accepter » chaque modification.

Vous pouvez modifier vos préférences de notifications e-mail dans le menu « Préférences de notifications », accessible en cliquant sur votre nom en haut à droite de l’écran.

#### **Synchronisation Outlook (Microsoft 365)**

Une application Microsoft 365 permet de synchroniser vos RDV vers votre agenda Outlook. Cette application ne fonctionne que pour les versions d’Outlook hébergées par Microsoft, pas pour les versions hébergées sur site.

Vous trouverez plus d’informations ci-dessous : [#synchronisation-outlook-microsoft-365-1](synchronisation-agenda.md#synchronisation-outlook-microsoft-365-1 "mention")

#### **Synchronisation WebCal**

WebCal est un protocole largement supporté par les logiciels de calendrier.

Nous vous fournissons une URL individuelle fournissant le contenu de votre agenda au format ICS. Cette URL est disponible dans le menu « Synchronisation d’agenda » (bouton « Synchronisation par lien WebCal »), accessible en cliquant sur votre nom en haut à droite de l’écran. Il suffit de copier cette URL dans votre logiciel de calendrier externe et la synchronisation se fera automatiquement.

La synchronisation WebCal n’est pas instantanée.\
\
La fréquence de mise à jour dépend de chaque logiciel de calendrier externe. Avec Google Agenda par exemple, la mise à jour peut prendre jusqu’à 12h. Avec Outlook, cette fréquence est généralement d’environ une heure, mais chaque logiciel peut se comporter différemment.

#### Synchronisation spécifique Outlook

Il existe deux grandes versions d’Outlook :

* Outlook hébergé à distance, aussi appelé Microsoft 365
* Outlook hébergé sur place par l’administration, aussi appelé Microsoft Exchange

Nous avons un prototype de synchronisation spécifique pour la version hébergée à distance (Microsoft 365). N’hésitez pas à nous contacter si vous souhaitez l’expérimenter sur votre territoire.

Nous ne fournissons pour l’instant pas de solution spécifique pour Outlook hébergé sur place (Microsoft Exchange). Certaines structures utilisant RDV Service Public et ce type d’Outlook ont cependant mis en place des solutions via webhooks (voir ci-dessous).

#### Synchronisation via webhooks

Cette solution demande un développement spécifique en interne par votre DSI.

Les webhooks sont une manière de communiquer entre deux systèmes d’information. Nous proposons d’émettre des webhooks vers le SI de votre organisation.

Il est possible de développer un logiciel dans votre SI pour recevoir ces webhooks et mettre à jour les calendriers des agents en conséquence. Cette solution est déjà en place dans plusieurs structures utilisant RDV Service Public.

Vous trouverez des informations techniques ici : [https://github.com/betagouv/rdv-service-public/blob/production/docs/api/webhooks/api-notifications-webhooks.md](https://github.com/betagouv/rdv-service-public/blob/production/docs/api/webhooks/api-notifications-webhooks.md)

### **Synchronisation avec La Suite numérique (CalDAV)**

La synchronisation CalDAV est actuellement en bêta de notre côté. Elle a été principalement testée avec le calendrier de La Suite numérique, mais reste compatible avec l’ensemble des agendas utilisant le standard CalDAV.\
\
Elle permet de synchroniser les événements de votre agenda RDV Service Public avec l’agenda de La Suite, dans les deux sens. Ainsi, un rendez-vous créé dans La Suite peut apparaître comme une indisponibilité dans RDV Service Public, empêchant les usagers de prendre rendez-vous sur ce créneau.

#### Étape 1 : création d’un mot de passe dédié à la synchronisation

Afin d’effectuer la synchronisation avec La Suite, il est nécessaire de créer un mot de passe dédié.

Il faut d’abord se rendre dans les paramètres de Messagerie, qui est l’agenda de La Suite numérique :

```
Réglages → Sécurité → Mots de passe d’applications.
```

Dans la section _« Ajouter des mots de passe »_, sélectionnez _« Client d’agenda (CalDAV) »_ puis donnez un nom de votre choix au mot de passe.

<figure><img src="../.gitbook/assets/520aed14-b71a-42ac-acea-81f792b90030.png" alt=""><figcaption></figcaption></figure>

Conservez le mot de passe généré.

{% hint style="info" %}
Si vous avez perdu le mot de passe généré, supprimez-le dans Mots de passe existants et recréez-en un nouveau.
{% endhint %}

#### Étape 2 : configuration de la synchronisation dans RDV Service Public

Sur RDV Service Public, cliquez sur votre nom en haut à droite, puis sélectionnez «_Synchronisation d’agenda_ ».&#x20;

<figure><img src="../.gitbook/assets/image (7).png" alt="" width="188"><figcaption></figcaption></figure>

Puis cliquez sur « _Connecter mon agenda via CalDAV_ ».

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
💡Si vous ne voyez pas le menu ci-après, rendez-vous directement sur cette page : [https://rdv.anct.gouv.fr/agents/calendar\_sync/caldav\_sync](https://rdv.anct.gouv.fr/agents/calendar_sync/caldav_sync)
{% endhint %}

Dans le formulaire qui s’affiche, renseignez les informations suivantes :

* **Nom d’utilisateur** : votre adresse e-mail utilisée pour la connexion à votre compte de La Suite.
* **Mot de passe** : le mot de passe généré dans l’étape 1.
* **URL de l’agenda CalDAV** : [https://messagerie.numerique.gouv.fr/dav/caldav](https://messagerie.numerique.gouv.fr/dav/caldav)

Vous pourrez ensuite choisir le calendrier à synchroniser si vous en avez plusieurs.

Si vous avez saisi les bonnes informations, tous vos rendez-vous à partir de la date du jour seront automatiquement envoyé dans le calendrier choisi.

### **Synchronisation Outlook (Microsoft 365)**

#### Distinction des versions d’Outlook <a href="#distinction-des-versions-doutlook" id="distinction-des-versions-doutlook"></a>

Il existe deux versions d’Outlook :

1. Outlook hébergé à distance (Microsoft 365)
2. Outlook hébergé sur place par l’administration (Microsoft Exchange)

{% hint style="warning" %}
**Nous proposons une solution de synchronisation uniquement pour la première version : Outlook hébergé à distance (Microsoft 365)**.
{% endhint %}

Ce guide décrit cette solution. N’hésitez pas à nous contacter si vous avez besoin d’aide pour la mettre en place sur votre espace.

RDV Service Public ne propose pour l’instant pas de solution de synchronisation clé en main pour Outlook hébergé sur place. Certaines structures utilisant RDV Service Public et ce type d’Outlook ont mis en place des solutions via webhooks, qui nécessitent du développement en interne.

#### Fonctionnement <a href="#fonctionnement" id="fonctionnement"></a>

Une application Microsoft Outlook 365 permet aux agents de synchroniser leur agenda RDV Service Public avec leur agenda Microsoft Outlook.

Cette application requiert les droits d’écriture sur les calendriers Outlook.

Elle utilise l’API de Microsoft pour créer et mettre à jour des événements correspondants aux RDV pris dans RDV Service Public.

#### Procédure à suivre <a href="#procedure-a-suivre" id="procedure-a-suivre"></a>

Pour que les agents puissent utiliser l’application Microsoft 365, un·e administrateur·ice du compte Outlook du département doit au préalable l’autoriser via un flux OAuth.

{% hint style="info" %}
Cette procédure doit être effectuée une seule fois pour tout un compte Microsoft 365
{% endhint %}

**Étape 1** : L’administrateur·ice Outlook du département doit être invité à créer un compte sur RDV Service Public.

**Étape 2** : Une fois connecté·e sur RDV Service Public, l’administrateur·ice doit cliquer sur son nom en haut à droite > _Synchronisation d’agenda_ > _Connecter mon compte Outlook (Microsoft 365)_

![Chemin à suivre pour la connexion Outlook](https://storage.gra.cloud.ovh.net/v1/AUTH_0f20d409cb2a4c9786c769e2edec0e06/padnumerique/uploads/874bafcf-66ea-4a17-b07f-23b1406d3c1b.png)

**Étape 3** : L’administrateur·ice doit accepter les permissions. Il faut nécessairement cocher la case **“Consentement pour le compte de votre organisation”** pour que les agents non-administrateur·ice puissent à leur tour utiliser l’application.

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption><p><em>L’application Oauth est actuellement indiquée comme “non vérifiée” car le processus de validation avec Microsoft n’a pas encore été finalisé.</em></p></figcaption></figure>

#### Sécurité et code source <a href="#securite-et-code-source" id="securite-et-code-source"></a>

Pour des raisons de sécurité et de confidentialité, les événements créés dans Outlook ne contiennent pas d’informations personnelles sur les usagers. Ils contiennent uniquement un lien vers RDV Service Public. Ce lien permet à l’agent, une fois authentifié et autorisé, d’accéder aux détails du rendez-vous.

Notre application Microsoft demande les permissions suivantes : `Calendars.ReadWrite` et `User.read` [voir la documentation Microsoft](https://learn.microsoft.com/en-us/graph/permissions-reference#calendarsreadwrite).

Le code source de RDV Service Public est accessible en open source sur [GitHub (betagouv/rdv-service-public)](https://github.com/betagouv/rdv-service-public) :

* **Configuration du client OAuth** : [https://github.com/betagouv/rdv-service-public/blob/production/config/initializers/omniauth.rb#L4](https://github.com/betagouv/rdv-service-public/blob/production/config/initializers/omniauth.rb#L4)
* **Code du client REST** : [https://github.com/betagouv/rdv-service-public/blob/production/app/models/outlook/api\_client.rb](https://github.com/betagouv/rdv-service-public/blob/production/app/models/outlook/api_client.rb)



### **Pourquoi certains RDV ne sont pas synchronisés dans mon calendrier externe ?**

Les raisons de ce genre de problèmes dépendent du type de synchronisation avec votre calendrier externe (voir question précédente).

Le mécanisme de synchronisation le plus répandu est celui utilisant les e-mails avec des pièces jointes ICS. Dans ce cas, la raison la plus fréquente pour laquelle une partie des RDV ne se synchronise pas c’est que vos préférences de notifications par e-mail sont trop restrictives.

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

Cf. cette page pour apprendre à modifier ces préférences : [notifications-agents.md](notifications-agents.md "mention")
