---
icon: envelope-dot
---

# Notifications agents

### **Notifications e-mail de rendez-vous**

RDV Service Public permet de recevoir des notifications par e-mail lorsqu’un rendez-vous est ajouté, modifié ou annulé dans un agenda. Cela permet aux agents qui le souhaitent d’être alertés en cas de changement dans leur planning.

Vous pouvez personnaliser vos préférences de notification dans le menu _**Préférences de notifications**_, accessible en cliquant sur votre nom en haut à droite de l’écran.

<figure><img src="../.gitbook/assets/image (1) (1).png" alt=""><figcaption></figcaption></figure>

Chaque e-mail contient une pièce jointe au format **ICS**, compatible avec la plupart des logiciels de calendrier. Votre calendrier externe reconnaîtra automatiquement ces mises à jour, bien que certains logiciels demandent une validation manuelle des modifications.

### **Problèmes de réception des e-mails envoyés par RDV Service Public**

#### Votre client mail classe nos e-mails en spam

Les e-mails provenant de l’adresse RDV Service Public peuvent être classifiés à tort comme du spam par votre client mail (Outlook, Thunderbird, etc.)

**Solution** : Dans votre boîte e-mail, vérifiez les dossiers « spam » ou « indésirables ». En complément, vous pouvez signaler l’adresse RDV Service Public comme n’étant pas un spam. De cette façon, vous recevrez les e-mails de RDV Service Public directement.

#### Un autre logiciel de filtrage d’e-mail classe nos e-mails en spam

Le domaine RDV Service Public peut être bloqué par un outil de protection des e-mails, tel que **MailinBlack**.

**Solution** : Autorisez notre adresse e-mail en suivant ces étapes :

* Connectez-vous à votre interface MailinBlack.
* Sur la page principale, sélectionnez l’onglet « Newsletter »
* Cliquez sur l’icône de droite et autorisez les adresses du domaine @rdv-solidarites.fr / @rdv-service-public.fr / @rdv-aide-numerique.fr
* Confirmez en validant le message "Autoriser les messages de ces domaines".

Cette autorisation est appliquée à titre individuel et vos collègues auront potentiellement le même problème. Vous pouvez suggérer au responsable technique de votre administration de consulter la section « Les e-mails de RDV Service Public ne sont pas reçus par les agents » ci-dessous pour corriger ce problème pour tout le monde.

#### Un problème temporaire sur les serveurs de RDV Service Public empêche l’envoi des e-mails

Il arrive que les serveurs de RDV Service Public rencontrent des ralentissements ou soient temporairement inaccessibles.

**Solution** : Vous pouvez suivre en temps réel l’évolution du dysfonctionnement sur notre [page de statut](https://rdv-service-public.instatus.com).

#### Un problème temporaire sur les serveurs de votre système informatique (SI) empêche la réception des e-mails

Il peut arriver que le système d’information ou le réseau interne sur lequel vous naviguez rencontre des ralentissements ou soit inaccessible temporairement.

**Solution** :

* Contactez le service informatique
* Vous pouvez effectuer les tests suivants pour comprendre si le problème vient du SI de votre service ou de RDV Service Public :
  * Demander à un collègue de vous envoyer un e-mail
  * Envoyez-vous un e-mail depuis une adresse personnelle (Gmail, Outlook, etc.)

Si le problème est lié au SI de votre service, nous ne pourrons malheureusement pas intervenir directement.

#### Votre adresse a été bloquée par notre fournisseur d’envoi d’e-mails

Votre adresse e-mail peut être bloquée par notre fournisseur d’envoi.

Cette situation peut se produire dans deux cas :

* vous avez cliqué sur les liens de nos e-mails qui vous permettent de vous désabonner
* le serveur mail de votre SI a refusé la réception des e-mails envoyés par RDV Service Public car il les considère comme du spam. Cela se produit suite à une classification manuelle d’un de nos mails comme du spam par un agent au sein de votre SI, ou par une classification automatique.

**Solution** : Envoyez-nous un e-mail à [support@rdv-service-public.fr](mailto:support@rdv-service-public.fr)

Si vous vous retrouvez dans cette situation, il est probable que plusieurs de vos collègues soient dans la même situation. Vous pouvez suggérer aux responsables techniques de votre SI de consulter les informations ci-dessous pour corriger le problème durablement et à l’échelle de tout votre service :

#### Les e-mails de RDV Service Public ne sont pas reçus par les agents

Si un des agents de votre service rencontre ce genre de problèmes de réception d’e-mails, il est probable que d’autres le rencontrent à leur tour. En tant que responsable technique vous avez la possibilité de configurer le SI pour corriger ces problèmes pour tous les agents.

Le but est de faire en sorte que les serveurs mail du SI ne refusent jamais les e-mails envoyés par RDV Service Public. L’idée est de mettre dans des listes d’acceptations tous les e-mails émis par RDV Service Public (on parle aussi de _whitelist_).

Il faut le cas échéant faire cette configuration à deux niveaux :

* le système de détection de spam natif du serveur mail de votre SI
* le(s) logiciel(s) de filtrage d’e-mail branchés sur votre serveur comme MailInBlack

Le plus robuste est d’ajouter dans les listes d’acceptations l’adresse IP suivante, nous envoyons tous nos e-mails depuis cette adresse :

```
212.146.241.127
```

Si vous ne trouvez pas l’option pour ajouter une IP dans une liste d’acceptation, vous pouvez en repli ajouter les domaines émetteurs suivants comme domaines de confiance :

```
reply.demo.rdv-solidarites.fr
reply.staging.rdv-service-public.fr
reply.rdv-service-public.fr
reply.demo.rdv-aide-numerique.fr
reply.demo.rdv-service-public.fr
reply.rdv-aide-numerique.fr
rdv-aide-numerique.fr
rdv-service-public.fr
reply.rdv-solidarites.fr
email.rdv-solidarites.fr
rdv-solidarites.fr
```

N’hésitez pas à nous contacter à support@rdv-service-public.fr pour que nous puissions vous aider à faire ces configurations.
