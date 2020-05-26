## Description :
En tant que formateur, il m'est possible de lister l'ensemble des évaluations du formateur.

## Tests d'acceptation/ tests fonctionnels :

1. La page affiche le nom du module, la session évaluée, ainsi que la date de l'effet de cette évaluation.

## Diagramme de séquence (Text UML):

@startuml
participant Navigateur
participant Vue
participant Controleur
participant Modèle

Navigateur -> Controleur: GET /evaluations
Controleur -> Controleur: récupere l'id du formateur à partir de la session;
Controleur -> Modèle:  List<Evaluation> evaluations = \nEvaluationDao.getEvaluationByFormateur(p.getId());

Controleur -> Vue: listeEvaluations.jsp 
Vue -> Navigateur: Liste des évaluations

@enduml

## Diagramme de séquence :

![](https://www.plantuml.com/plantuml/png/NL4nRW8n4EpzYkc00j8V124IG942LPGgZOKNvCZObjT6uZUKy8xxM0m1V5oryixip6WCY0b76MBQ6U7pr6ljfOrOoRtUoaWfFAs_4psztvoDmPasRUbKVJ8aH951VznWLrZCll12UscIZDfP5WLiKqDzNYTFWM0wMa4bR5pO_QlMHroD0rI69PYOizom9NSBL06VckDezl0Tev41h_Yn1NkNRh2bM1RJm_nktFKNw4DrUxsXQ9dbaYgOx4Fbb0U_x24oT66KMgfh8Chf6VMvKOUOa5NvL_u0)