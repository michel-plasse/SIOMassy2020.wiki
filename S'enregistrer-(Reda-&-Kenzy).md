En tant utilisateur, je dois pouvoir Saisir : 
1/ nom
2/ prenom
3/ email
4/ mot de passe 




1. Créer une classe InscriptionServlet.java dans le package controller.
2. Créer une classe Inscription.jsp dans la partie Web pages. 
3. Création d'une méthode afin d'ajouter une personne à la base de données


******************************Tests d'acceptation***************************

Pour s'inscrire, je dois entrer mon nom, prénom, email et mot de passe et 
cliquer sur un bouton de s'inscrire:

1. Si l'un des champs est vide, je suis averti.
2. Si mon adresse mail est inconnue, je reçois un mail de confirmation
3. Si elle est reconnue, je suis averti que cette adresse existe déjà.
4. Si elle est invalide, il m'est demandé de choisir une autre adresse.
5. Je dois saisir alors le nouveau mot de passe
6. Je dois choisir un nouveau mot passe (pour l'instant pas de contraintes).

********************************Implémentation******************************

********************************Commentaire Mr Plasse***********************

se: Réda et Kenzy, s'enregistrer est bizarre, ça mélange s'enregistrer et renouveler son mot de passe. Mettez la conception après, avec le diagramme de séquence. "En tant qu'utilisateur, je peux m'enregistrer, si bien que je pourrai accéder aux services de l'application". Tests d'acceptation : "je dois saisir etc." est le 1er. Il y manque le mot de passe confirmé (on demande toujours de le saisir 2 fois). Pour le 4e (si elle est invalide ...), que veut dire "invalide" ? Donnez les contraintes sur le mot de passe (renvoyez simplement à celle sur "renouveler mon mot de passe", mais tenez-en compte dans votre code.
Au passage, nous voyons là que des fonctionnalités ont parfois des éléments en commun. En l'occurrence, les règles qui font qu'un mot de passe est valable devraient être mises en commun. Où ? On peut ajouter une méthode "boolean estValide()" dans la classe Personne, et vos deux codes (inscription + changement de mot de passe) y feront appel.