Afficher le résultat d'un questionnaire ponctuel

En tant que professeur je peux Afficher le résultat d'un questionnaire ponctuel

**# ### TEST D'ACCEPTATION**
1. La liste des questionnaires ponctuel affiche un tableau de 5 colonnes : nom, prénom, session, date, notes.
1. Filtrer par critères est possible : Nom, Prénom, Notes, dates, session.
1. Cliquer sur une ligne renvoie aux résultats du questionnaires : réponses aux questions vraie/fausse.


DIAGRAMME DE SEQUENCE : 

![](https://image.noelshack.com/fichiers/2020/18/2/1588067614-uml.jpg)

Texte UML : 

@startuml
participant Navigateur 
participant Vue

Navigateur -> Controleur: GET /afficherResultat 
Controleur -> Controleur: vérifieFormateur
Controleur -> Vue: resultatQuestionnaire.jsp 
Vue -> Navigateur: Tableau des résultats
@enduml



