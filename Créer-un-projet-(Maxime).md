En tant que formateur, je peux créer un projet:

1. Je dois saisir le titre, la date de début et de fin, et choisir la session de formation associée.
1. La session doit être en cours.
1. Une fois validé, le projet apparait dans la liste de mes projets.
1. Il apparait aussi dans la liste des projets des stagiaires de la session.

@startuml 

participant Navigateur 

participant Vue 

Navigateur -> Controleur: GET /creerProjet

Controleur -> Controleur: vérifie que la personne est formateur

Controleur -> Vue: Projet.jsp

Vue -> Navigateur: formulaire pour créer le projet

Navigateur -> Controleur: POST /nouveauProjet avec nomFormateur, session, dateDebut, dateFin

Controleur -> Controleur: vérifie que la session existe \net que le projet n'existe pas deja

Controleur -> Modele: nouveau projet

@enduml