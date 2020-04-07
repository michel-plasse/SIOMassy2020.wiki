# En tant que créateur d'un canal, je peux gérer ses membres, si bien que j'ai la main dessus" (ou "que la gestion est décentralisée"). 
## Tests fonctionnels
1. la liste des membres actuels du canal est affichée
1. je peux saisir le prénom ou le nom d'un membre à ajouter dans une zone de texte
1. cette zone dispose d'une suggestion de saisie affichant les 10 premiers membres dont le nom ou le prénom contient ma saisie.


**Diagramme de séquence avec PlantUml**

@startuml
actor navigateur

participant vue 
participant controleur
participant modele

navigateur -> modele : accéder aux membres du canal // GET
modele --> vue: afficher les membres du canal

navigateur -> controleur: on veut saisir un prénom et un nom
controleur --> vue: page jsp de saisie de prenom et de nom
vue --> navigateur: formulaire de saisie de prenom et de nom// POST

navigateur -> controleur: saisir le prenom et le nom
controleur -> modele: insérer le prenom et le nom dans la bdd
modele --> controleur: insertion dans la bdd
controleur --> navigateur: chargement de l'insertion validée
@enduml