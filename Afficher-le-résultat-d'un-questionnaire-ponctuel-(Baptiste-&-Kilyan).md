Afficher le résultat d'un questionnaire ponctuel
Cette fonctionnalité permet d'avoir un feedback concernant le niveau des élèves, leurs lacunes ..
En tant que formateur je peux Afficher le résultat d'un questionnaire

## TEST D'ACCEPTATION

1. Dans un tableau affiche les résultats date de passage, durée, numéro du questionnaire.
1. Pour chaque stagiaire elle affiche la note, le nom et le prénom de la personne, le début et la fin du passage du questionnaire.
1. Filtrer par critères est possible : Nom, Prénom, Notes, dates, session.
1. Cliquer sur une ligne affiche le résultat du stagiaire : réponses aux questions vraie/fausse.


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



