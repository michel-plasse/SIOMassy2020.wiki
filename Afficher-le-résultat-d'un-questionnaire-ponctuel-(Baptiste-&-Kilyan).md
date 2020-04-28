Afficher le résultat d'un questionnaire ponctuel

En tant que formateur je peux afficher le résultat d'un questionnaire si bien que j'ai un feedback concernant le niveau des élèves, leurs lacunes ...

## TEST D'ACCEPTATION

1. La page affiche le titre du questionnaire, sa date, sa durée, ainsi que son numéro.
1. Pour chaque stagiaire elle affiche la note, le nom et le prénom de la personne, le début et la fin du passage du questionnaire.
1. Cliquer sur une ligne affiche le résultat du stagiaire : réponses aux questions


## DIAGRAMME DE SEQUENCE : 

![](http://www.plantuml.com/plantuml/png/RL31IWCn4BtdA-Qc8brHRwjRYxM8888WdlOIcsaPoIRRPARW9zNVs1ypko9BrXv2cFVclNcyHMGTM1ghslJJcbhj65xqdhQQKK86lmigDN8mcyFIEmxUfgc4nzKRN0ICObdpgs1ayivf2dX79fkhowjhDKgdHllk46X323j1i2V2P2aE9skNN63ZGpEC4uy7xKl83YK4J7eL54LnKxkCX5sMgNRGxnPRvFkl9tCwoNoMvCyK-NRfMy8vhFilGlMd6U3uNpN9c3eiuMX9nMTiLQBxhR7a4bPknjqt8nZ94zVk75X_MDG21YE4xl1h6vLQe3FIs1y0)

Texte UML : 


<pre>
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /resultatQuestionnaire?idQuestionnaire=123
Controleur -> Controleur: vérifie que l'utilisateur\nest formateur
Controleur -> Dao: QuestionnaireDao dao = ...;\nQuestionnaire questionnaire=\n  dao.getById(idQuestionnaire);\nList<Copie> copies = dao.getCopies(idQuestionnaire);
Controleur -> Vue: resultatQuestionnaire.jsp
Vue -> Navigateur: En-tête du questionnaire\n+ tableau des résultats

@enduml

<pre>

