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