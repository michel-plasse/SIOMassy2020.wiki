# Afficher un projet et ses équipes
En tant que formateur je peux afficher un projet et ses équipes, si bien que j'en ai une vue globale et sais qui travaille avec qui.

## Tests d'acceptation
1. La page affiche le nom du projet et ses dates de début et de fin.
1. Elle liste les équipes bloc par bloc.
1. Chaque équipe liste ses membres avec prénom et nom.
1. Le créateur de chaque équipe est en gras.

## Diagramme de séquence
![Diagrammes de séquence](https://raw.githubusercontent.com/michel-plasse/SIOMassy2020/master/doc/afficher-projet-sequence.png)
<pre>
## Description textuelle
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /projet?idProjet=12
Controleur -> Dao: ProjetDao dao = ...\nList<Projet> projets = dao.getById(idProjet);
Controleur -> Vue: projet.jsp
Vue -> Navigateur: détail du projet

@enduml
</pre>
