En tant que formateur je peux créer une évaluation si bien que je remplisse le module, la session ainsi que la date et l'heure de l'évaluation.


# TEST D'ACCEPTATION
1. La page affiche un formulaire qui permet de choisir les modules, les sessions et la date et de remplir l'heure de l'évaluation.
2. Cliquer sur valider. 
3. Si les champs sont correctes l'évaluation est créé et le formateur est rediriger vers la liste des évaluations

# DIAGRAMME DE SEQUENCE (TEXTUML)

@startuml

participant Navigateur
participant Vue
participant Controleur
participant Modèle


Navigateur -> Controleur: POST /CreerEvaluationServlet\navec idModule, idSessionFormation, dateHeure
Controleur -> Modèle: new Evaluation(...);\nEvaluationDao\ndao.insertEval;
Controleur -> Controleur: Vérifie que tous les champs sont remplis
Controleur -> Navigateur: response.redirect("/ListeEvaluations.Jsp")

@enduml

![](https://www.plantuml.com/plantuml/img/NP5DQWCn34RtFeN8Ae7KsK-W1DAM4Fe7KxAQZHahhS5Zkv8ylL9xZboiJYaucPqaFzudh0sB8Sc3LogLmlKkcI3mR4RtRWGpNOqF6Q_wRGn2qK-nfsXFtnwLKjK3DxSNU0ElB-qRhBQ4IFUZyTc8Yw556ZrA5yo8FJXRHDdZibGjCXVW8TBmHox15kskg51LxJdaFxo1W5zGrNEjzMBTXJgvCx4BraJj0YF9-M4zSLqkV3Zza3iwXC-C834pU6JeFyoG6BY0G3WaxtZYg5_G589JB6cQq3h2NkQprQDZmReLwpsdsKAf3GPRxl8B)