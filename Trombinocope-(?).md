# Trombinoscope
En tant que membre, je peux afficher le trombinoscope d'une session de formation, si bien que je peux me rappeler le nom de ses membres

## Tests d'acceptation
1. L'url comporte le n° de la session de formation
1. Les stagiaires de la session sont affichées en tableau
1. Le tableau est adaptatif : il affiche autant de stagiaires en largeur que possible (afin d'optimiser la place)
1. Chaque stagiaire affiche la photo, le prénom, le nom, et l'adresse email
1. Un clic sur l'adresse email crée un message (email) vide au stagiaire
1. Un bouton "envoyer un mel" permet de créer un message (email) vide à tous les stagiaires affichés

## Diagramme de séquence
![Diagramme de séquence du trombinoscope](https://github.com/michel-plasse/SIOMassy2020/blob/master/doc/trombinoscope-sequence.png)

<pre> 
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /trombinoscope?idSession=...
Controleur -> Controleur: vérifie que idSession\nest entier
Controleur -> Dao: List<Personne> stagiaires =\nPersonneDao.\ngetByIdSessionFormation(idSession);
Dao -> SGBD: SELECT ...
SGBD -> Dao: lignes
Dao -> Controleur: stagiaires
Controleur -> Vue: trombinoscope.jsp
Vue -> Navigateur: tableau des stagiaires
@enduml
</pre>