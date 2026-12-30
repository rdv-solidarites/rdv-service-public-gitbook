---
icon: map-location
---

# Configurer son espace

En tant qu’_Agent Admin d’Espace_, votre rôle est de configurer l’espace RDV Service Public de manière à ce que vos agents disposent d’une solution adaptée à leurs réalités métier. Votre rôle d’administrateur vise à offrir aux agents un cadre simple, cohérent et efficace pour simplifier le déploiement et l'utilisation.

***

* Périmètre d’accès : tous les agendas, organisations et services de l’espace
* Périmètre de configuration : espace et toutes les organisations
* Tâches : créer l’espace, structurer les organisations et les services, nommer les _Agents Admin_ dans les organisations et nommer d'autres _Agent Admin d'Espace_

***

<mark style="color:blue;">**Plus de détails sur chaque option :**</mark>

<details>

<summary><strong>Agents</strong></summary>

En tant qu’**Administrateur d’Espace**, vous avez la possibilité d’inviter des agents à rejoindre votre espace RDV Service Public.

#### Inviter un agent

Pour inviter un agent :

1. Saisissez l’adresse e-mail de l’agent.
2. Sélectionnez le ou les services auxquels il sera affecté.
3. Associez-le à la ou aux organisations concernées.

{% hint style="danger" %}
**Vous devez inviter les agents individuellement. Il n'est pas possible d'envoyer des invitations à plusieurs adresses e-mail simultanément.**

**L’invitation doit être validée par l’agent dans un délai d’une semaine. Passé ce délai, vous devrez procéder à une nouvelle invitation.**
{% endhint %}

Une fois l’invitation envoyée, l’agent recevra un e-mail contenant un lien lui permettant de rejoindre votre espace.\
L’agent devra obligatoirement valider cette invitation avant que vous puissiez gérer ses paramètres.

#### Gérer les droits d'accès des agents

Après validation de l’invitation par l’agent, vous pourrez :

* Modifier ses affectations aux services et organisations.
* Définir ou ajuster ses droits d’accès au sein de chaque organisation.

</details>

<details>

<summary><strong>Webhook</strong></summary>

Les **webhooks** permettent à **RDV Service Public** de communiquer automatiquement avec le système d’information (SI) de votre organisation.

**RDV Service Public peut envoyer des notifications à votre SI lorsqu’un événement a lieu**, comme :

* La création d’un rendez-vous.
* La modification d’un rendez-vous.
* L’annulation d’un rendez-vous.

Votre équipe informatique peut développer un module dans votre SI pour :

* **Recevoir ces notifications en temps réel.**
* **Mettre à jour automatiquement vos calendriers internes, logiciels métiers, etc.**

Cette intégration vous permet de :

* Automatiser certaines tâches (mise à jour de calendriers, notifications internes, etc).
* Réduire les saisies manuelles.
* Offrir une meilleure synchronisation entre **RDV Service Public** et vos outils internes.

Pour les détails techniques et la mise en place, vous pouvez consulter la documentation dédiée :\
[Accéder à la documentation technique - Notifications Webhooks](https://github.com/betagouv/rdv-service-public/blob/production/docs/api/webhooks/api-notifications-webhooks.md)

</details>

<details>

<summary><strong>Fiches usagers</strong></summary>

En tant qu’**Administrateur d’Espace**, vous pouvez personnaliser les informations affichées dans les fiches usagers.

Vous avez la possibilité :

* D’**ajouter des champs personnalisés** qui seront visibles dans les fiches usagers.
* De **masquer certains champs** que vous ne souhaitez pas afficher.

Ces ajustements vous permettent d’adapter les fiches aux besoins spécifiques de votre organisation et de vos agents.

{% hint style="warning" %}
**Les modifications que vous apportez s’appliqueront à l’ensemble des organisations et des services de votre espace.**
{% endhint %}

</details>

<details>

<summary><strong>Fiches RDV</strong></summary>

En tant qu’**Administrateur d’Espace**, vous avez la possibilité de personnaliser l’affichage des **fiches RDV** en activant ou désactivant certains champs selon les besoins de vos organisations.

Pour ce faire, cliquez sur votre nom en haut à droite, puis « Paramètres de \[nom de votre espace] ».

<figure><img src="../.gitbook/assets/Sans titre.png" alt=""><figcaption></figcaption></figure>

Cliquez ensuite sur la tuile « Fiches rendez-vous ».

<figure><img src="../.gitbook/assets/Sans titre 2.png" alt=""><figcaption></figcaption></figure>

Vous pourrez ensuite activer ou désactiver votre les différentes options décrites ci-après.

{% hint style="info" %}
Si vous ne voyez pas « Paramètres de \[nom de votre espace] », c’est que vous n’êtes pas administrateur de celui-ci. Nous vous invitons donc à contacter votre administrateur d’espace.
{% endhint %}

**Champ Contexte**

Le champ **Contexte** permet aux agents, lors de la prise de rendez-vous, d’ajouter des informations complémentaires utiles à la gestion du rendez-vous.\
Ces informations sont :

* **Uniquement visibles en interne**, par les agents disposant des droits d’accès au rendez-vous concerné.
* Non accessibles aux usagers.

{% hint style="warning" %}
**Lorsque ce champ est désactivé, il est masqué dans l’interface.**\
**Les informations déjà saisies resteront enregistrées mais ne seront plus visibles.**
{% endhint %}

#### Salle d’attente

Vous pouvez également configurer les paramètres liés à la **salle d’attente**, notamment :

* Définir le **mode de notification des agents** lorsqu’un usager est présent en salle d’attente (notification visuelle, par mail).

</details>

<details>

<summary><strong>Motifs</strong></summary>

Le motif est la raison du rendez-vous. Il permet de catégoriser les prises de rendez-vous, d’informer l’agent sur le contenu attendu et d’affiner les options (présentiel, téléphone, visio, option de prise de rendez-vous en ligne).

En tant qu’Administrateur, vous pouvez créer des **motifs à l’échelle de votre espace**. Cela vous permet de mutualiser les motifs entre plusieurs organisations, sans avoir à les recréer pour chacune.

Lors de la création, vous pouvez sélectionner les **organisations concernées** par ce motif.

La page de détails d’un motif (menu _**Configuration**_ > _**Motifs de rendez-vous**_) est organisée en plusieurs sections :

***

#### **Information générale**

Un motif est avant tout un objet de rendez-vous qui se configure par un nom, une durée par défaut, un type et un service associé.

{% hint style="success" %}
**Vos motifs seront accessibles par les agents des services associés**
{% endhint %}

Les agents pourront créer des plages de disponibilités avec des motifs configurés et ainsi faciliter la recherche de créneaux dans votre organisation et planifier des rendez-vous.

Si vous souhaitez proposer plusieurs modalités de rendez-vous (sur place, par téléphone, par visioconférence ou à domicile) ou plusieurs durée par défaut (30 minutes ou 60 minutes) pour un même motif, il sera nécessaire de dupliquer et créer plusieurs motifs.

***

#### **Réservation en ligne**

Un motif peut-être ouvert ou non à la prise de rendez-vous en ligne. Vous pouvez gérer cette option depuis le menu _**Réservation en ligne**_ (menu de gauche) ou depuis la page de détails du motif, avec le bouton _**Ouvrir à la réservation en ligne**_.

{% hint style="success" %}
**Une pastille&#x20;**_**en ligne**_**&#x20;s'affichera pour chaque motif.**
{% endhint %}

Dès lors que vous ouvrez la prise de rendez-vous en ligne pour un motif, vous accéderez à des options de configurations supplémentaires liées au **délais minimum et maximum de réservation** (section _**Options de réservation**_). En configurant ces options, vous pouvez limiter la visibilités des disponibilités des plages de disponibilités des agents dans le parcours de prise de rendez-vous en ligne.

Aussi, vous pouvez offrir la possibilité à vos usagers de **modifier leur créneau de rendez-vous en autonomie**. Un bouton déplacer le RDV s'affichera depuis leur récapitulatif de rendez-vous accessible depuis les notifications email et SMS.

***

#### **Consignes à destination de l’usager**

Vous pouvez personnaliser les consignes d’un motif depuis la section _**Consignes à destination de l’usager**_ de la page du motif, en cliquant sur _**Modifier la section**_.

Trois messages peuvent être configurés :

* **Avant le rendez-vous** (champ _**Instructions à accepter avant la prise du RDV**_) : dans le parcours de prise de rendez-vous en ligne, sous la forme d’une modale que l’usager doit accepter pour poursuivre.
* **Après le rendez-vous** (champ _**Instructions affichées après la prise du RDV**_) : dans le récapitulatif du rendez-vous, notamment sur l’écran de confirmation et depuis le lien _**Infos/Annulation**_ du SMS, ainsi que dans les e-mails de création, de modification et de rappel.
* **En cas d’annulation** (champ _**Message d’avertissement en cas d’annulation**_) : dans la modale affichée lorsque l’usager demande à annuler son rendez-vous ou sa participation.

</details>

<details>

<summary><strong>Services</strong></summary>

Vous pouvez gérer les services auxquels vos agents peuvent être affectés dans les différentes organisations.

Vous avez la possibilité d’**activer un service** pour qu’il soit disponible dans votre espace.

Vous pouvez également **désactiver un service**. Les agents ne pourront alors plus être affectés à ce service.

{% hint style="info" %}
**Si le service souhaité n’apparaît pas dans la liste proposée, vous pouvez le créer vous-même :** [#creer-un-nouveau-service](../fonctionnalites/services.md#creer-un-nouveau-service "mention")
{% endhint %}

</details>

<details>

<summary><strong>Organisations</strong></summary>

En tant qu’administrateur, vous pouvez accéder à la liste de vos organisations présentes dans votre espace et consulter ou modifier leur configuration.

Vous avez également la possibilité d’ajouter une nouvelle organisation à votre espace.

</details>

<details>

<summary>Calendrier</summary>

Par défaut, les dimanches sont cachés du calendrier et les jours fériés sont automatiquement considérés comme des jours où tous les agents sont indisponibles.

Cependant, si votre service travaille le dimanche et/ou les jours fériés, vous pouvez activer l'option de ce menu pour que les dimanches et les jours fériés soient considérés comme des jours normaux.

Vos agents pourront alors ouvrir des créneaux sur ces jours.

</details>

{% hint style="success" %}
Vous trouverez également des informations complémentaires dans la [**Foire Aux Questions**​](faq.md)
{% endhint %}
