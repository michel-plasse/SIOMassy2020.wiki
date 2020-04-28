
Pré-requis : 
Être connecté.
L’utilisateur ne peut modifier que les informations qui le concernent (la mise à jour des informations relatives à « est-Formateur », ou « est-Administratif » seront traités dans une autre fonctionnalité.

Fonctionnalités attendues :
1)	Lorsque je clique sur le choix « Modifier profil » sur le menu disponible à l’internaute, l’écran « Modifier Profil » s’affiche.

2)	Le formulaire affiche les informations présentes sur mon profil
  a) L'identifiant 
  b) Le nom
  c) le prénom
  d) l'adresse mail
  e) la photo
  f) un libellé indiquant le profil de l'utilisateur parmi 3 valeurs possibles ("est formateur" si boolean "est-Formateur = 1; "est administratif" si le boolean "est administration" est égal à 1. Si les deux booleans sont à zéro alors le libellé "Stagiaire est affiché".
  
     3) Les informations Identifiant Personne, "est formateur", "est administration" ne sont pas modifiables.

    4) Sur la page je peux abandonner à tout moment (bouton "abandon" présent) et retourner sur l'écran Menu

    5) Je peux cliquer à tout moment sur un bouton "valider"

    6) Toutes les informations sont modifiables

    7) Je peux valider uniquement si : 
    a) Le "nom" saisie est alimenté
    b) Le "prénom" saisie est alimenté
    c) l'adresse mail est alimentée, 
    d) l'adresse email ne comporte que les caractères suivants :  
                  * alphabétique de a à z
                  * numérique de 0 à 9
                  * comporter un @
                  * etc...
    e) je peux supprimer la photo
    f) s’il n'y a pas de photo, je peux en ajouter une
    g) Pour charger une photo, 
                        * un bouton "parcourir" est affiché.
                        * quand je clique sur "parcourir", le navigateur de mon ordinateur s'ouvre pour que je puisse sélectionner l'image que je souhaite
                        * je peux ajouter une photo dont la taille est <= 150 ko
                        * un message d'anomalie s'affiche si je veux charger une photo > 150 ko
                        * une barre de progression s'affiche pendant le chargement de l'image
   h) La présence d'une photo est facultative

   8) Quand je clique sur "Valider", l'écran devient non modifiable et je peux confirmer la demande de mise à jour

   9) Je peux cliquer sur annuler et dans ce cas, l'écran redevient modifiable

   10) Je peux confirmer la mise à jour,   

   11) Lorsque je confirme la mise à jour, la mise à jour de la base est faite :
* Si la mise à jour se passe bien, alors l’écran se réaffiche avec les données non modifiables et une fenêtre affichant le message « Mise à jour des données personnelles faites »
* Si la mise à jour rencontre une difficulté, alors l’écran se réaffiche avec un message « Pb technique rencontrée lors de la mise à jour ».

   12) Lorsque l’utilisateur valide le message affiché après la mise à jour, l’écran « Menu » se présente
