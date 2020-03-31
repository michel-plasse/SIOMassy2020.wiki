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

Si l'un des champs est vide, je suis averti.
Si mon adresse mail est inconnue, je reçois un mail de confirmation
Si elle est reconnue, je suis averti que cette adresse existe déjà.
Si elle est invalide, il m'est demandé de choisir une autre adresse.
Je dois saisir alors le nouveau mot de passe
Je dois choisir un nouveau mot passe (pour l'instant pas de contraintes).

********************************Implémentation******************************
