
En tant que membre, je peux demander à renouveler mon mot de passe, si bien que je conserve toujours l'accès à la plate-forme.

## Tests d'acceptation
1. je dois saisir mon adresse email et cliquer sur un bouton de confirmation
1. si mon adresse est inconnue, j'en suis averti
1. si elle est reconnue, je reçois un email contenant un lien
1. Le lien contient un code dépendant du temps
1. Je dois saisir alors le nouveau mot de passe
1. je dois resaisir le nouveau mot passe pour le confirmer.
1. le nouveau mot de passe doit être différent de l’ancien mot de passe
1. le mot de passe doit avoir un nombre minimum de caractères (8), au moins un nombre, au moins une majuscule
1. Je reçois un mail me confirmant que le mot de passe a été changé.
1. Je peux me connecter avec le nouveau mot de passe  


## Implémentation
Le code de vérification doit être identique a celui envoyer pour  donner le droit de modifier la basse de données.


## Diagramme de séquence


![rappel-mdp-sequence](https://user-images.githubusercontent.com/57434173/78670748-881e9580-78de-11ea-8846-878284028b60.png)
<pre>
## Description textuelle
@startuml
participant Navigateur
participant Vue

== Demander à rappeler (changer) son mot de passe ==
Navigateur -> Controleur: GET /rappelMdp
Controleur -> Vue: rappelMdp.jsp
Vue -> Navigateur: formulaire\npour saisir email

Navigateur -> Controleur: POST /rappelMdp\navec email
Controleur -> Controleur: vérifie saisie\ngénère token
Controleur -> Dao: PersonneDao dao = ...;\ndao.setJeton(email, token);\navec date d'expiration
Controleur -> SMTP: envoi mail avec lien vers\n/changerMdp?token=...

== Changer le mot de passe suite au mail reçu ==
Navigateur -> Controleur: GET /changerMdp?token=...
Controleur -> Controleur: vérifie token présent
Controleur -> Dao: PersonneDao dao = ...;\nPersonne personne =\n dao.getByToken(token);
Controleur -> Controleur: vérifie personne != null
Controleur -> Vue: changementMdp.jsp
Vue -> Navigateur: formulaire\navec token en hidden

Navigateur -> Controleur: POST /changerMdp\navec token, mdp1, mdp2
Controleur -> Controleur: vérifie mdp1 correct\net mdp1.equals(mdp2)
Controleur -> Dao: PersonneDao dao = ...;\ndao.changerMdp(token, mdp1)
Controleur -> SMTP: mail "mot de passe changé"
Controleur -> Vue: message.jsp
Vue -> Navigateur: mot de passe changé
@enduml
</pre>