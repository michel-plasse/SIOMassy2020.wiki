Afficher le résultat d'un questionnaire ponctuel

En tant que professeur je peux Afficher le résultat d'un questionnaire ponctuel

## TEST D'ACCEPTATION

1. La liste des questionnaires ponctuel affiche un tableau de 5 colonnes : nom, prénom, session, date, notes.
1. Filtrer par critères est possible : Nom, Prénom, Notes, dates, session.
1. Cliquer sur une ligne renvoie aux résultats du questionnaires : réponses aux questions vraie/fausse.


## DIAGRAMME DE SEQUENCE : 

![](http://www.plantuml.com/plantuml/png/NOz12i9034NtEKKkeEwxa8AeEq4fxcERQcGwKpAPtgddwCKSLB1s5PB__azIHYErr3deSvLQUlA69nhaJiP9yMz-JGmm4rTRt0Ll6bpk2ZpkAznGsqhzOBrmJCx847x8qZ1CeqehV0ZQlHCNRDvNe7w3pecZIV2UH7dzZ3r2rZCsExV0YcwEAM734NKQFzO802Nx9l_v0W00)

Texte UML : 

@startuml

participant Navigateur 

participant Vue

Navigateur -> Controleur: GET /afficherResultat 

Controleur -> Controleur: vérifieFormateur

Controleur -> Vue: resultatQuestionnaire.jsp 

Vue -> Navigateur: Tableau des résultats

@enduml



