En tant que formateur, je peux créer un projet:

1. Je dois saisir le titre, la date de début et de fin, et choisir la session de formation associée.
1. La session doit être en cours.
1. Une fois validé, le projet apparait dans la liste de mes projets.
1. Il apparait aussi dans la liste des projets des stagiaires de la session.

## DIAGRAMME DE SEQUENCE:

![](https://www.plantuml.com/plantuml/img/NP2nRi8m48PtFyM_jGmDUn28ggtOK8UAYSLAZifHOeVBNVfCF0SlneL4Ic6mxBlF-dwVtROJpw9DxLhRGn5Q7mLxtuTVBwJyq3ueEJSpl6tmaQ9mggtAiVlwmR9W8lxcL96u6JvVxQyN3gT0E2kXVb49TUZkqcEaJd1At8pvZuvFdtAqTxiTKTfQ8ykorJ6EcHDyhvBAzK968_rXPA-B9vlDa-FVWxEgQvqr1pQFQO6a0ZyeYL4IOjAUl4BZ5EVSbc9fltW3)

uml:

<pre>


@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /creerProjet
Controleur -> Controleur: vérifie que l'utilisateur\nest formateur
Controleur -> Dao: projetDao dao = ...;\nProjet projetAjoutée = new Projet()
Controleur -> Vue: creerProjet.jsp
Vue -> Navigateur: peut ajouter de nouveau un projet

@enduml

<pre>

