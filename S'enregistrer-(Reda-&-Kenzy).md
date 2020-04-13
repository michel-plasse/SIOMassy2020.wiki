En tant utilisateur, je dois pouvoir Saisir : 
1/ nom
2/ prenom
3/ email
4/ mot de passe 




1. Créer une classe InscriptionServlet.java dans le package controller.
2. Créer une classe Inscription.jsp dans la partie Web pages. 
3. Création d'une méthode afin d'ajouter une personne à la base de données


******************************Tests d'acceptation***************************

Pour s'inscrire, je dois entrer mon nom, prénom, email ,mot de passe et une confirmation de mot de passe puis  
cliquer sur un bouton de s'inscrire:

1. Si l'un des champs est vide, je suis averti.
2. Concernant l'adresse mail:
       * Si mon adresse mail est inconnue dans la bd, je reçois un mail confirmant l'inscription
       * Si l'adresse mail est déjà connue dans la bd, je suis averti que cette adresse existe déjà.
       * Si l'adresse est invalide, il m'est demandé de choisir une autre adresse.

3. Concernant le mot de passe, 
       * Je dois choisir un mot de passe avec des contraintes de choix (exemple au moins 8 caractères ...).
       * Pour la confirmation de mot de passe, il faudrait que le mot de passe saisit en confirmation soit identique au mot de passe choisit et valide précédemment.


***



## Diagramme de séquence d’inscription 

Le diagramme représenté dans la figure ci-après  décrit les scénarios possibles lors d’une inscription d’un visiteur.

![](https://github.com/michel-plasse/SIOMassy2020/blob/reda/doc/sd_inscription.png)

En effet : Le visiteur demande l’accès à l’interface inscription, la requête est renvoyée au  contrôleur , la réponse du contrôleur est le lien de l’interface inscription, le visiteur reçoit le formulaire d’inscription et le remplis, le contrôleur vérifie les types des données, si ils ne sont pas valides ou le mail est déjà existant dans la base de données, un message d’erreur lui sera affiché au niveau de la vue sinon, le contrôleur récupère les données saisies et crée l’objet Personne et il l’envoi au modèle, ce dernier le renvoi à la base de données. Les informations de la personne créée sont enregistrées dans la base de données , le contrôleur envoi un mail de confirmation au nouvel inscrit et la vue affiche un message de confirmation de l’inscription.


@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /inscription
Controleur -> Vue: inscription.jsp
Vue -> Navigateur: formulaire vierge
Navigateur -> Controleur: POST /inscription\nnom, prenom, email, mdp1, mdp2
Controleur -> Controleur: vérifie saisie
Controleur -> Dao: Personne personne = new ...;\nPersonneDao dao = ...;\ndao.insert(personne);\nJavaMailUtil.sendMail
Dao -> SGBD: INSERT ...
Dao -> Navigateur: envoi du mail de confirmation
Dao -> Controleur: Personne créée
Controleur -> Vue: connexionOK.jsp
Vue -> Navigateur: Message d'inscription \nréussie
@enduml




********************************Commentaire Mr Plasse***********************

se: Réda et Kenzy, s'enregistrer est bizarre, ça mélange s'enregistrer et renouveler son mot de passe. Mettez la conception après, avec le diagramme de séquence. "En tant qu'utilisateur, je peux m'enregistrer, si bien que je pourrai accéder aux services de l'application". Tests d'acceptation : "je dois saisir etc." est le 1er. Il y manque le mot de passe confirmé (on demande toujours de le saisir 2 fois). Pour le 4e (si elle est invalide ...), que veut dire "invalide" ? Donnez les contraintes sur le mot de passe (renvoyez simplement à celle sur "renouveler mon mot de passe", mais tenez-en compte dans votre code.
Au passage, nous voyons là que des fonctionnalités ont parfois des éléments en commun. En l'occurrence, les règles qui font qu'un mot de passe est valable devraient être mises en commun. Où ? On peut ajouter une méthode "boolean estValide()" dans la classe Personne, et vos deux codes (inscription + changement de mot de passe) y feront appel.



