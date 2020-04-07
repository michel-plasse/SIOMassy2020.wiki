# En tant que créateur d'un canal, je peux gérer ses membres, si bien que j'ai la main dessus" (ou "que la gestion est décentralisée"). 
## Tests fonctionnels
1. la liste des membres actuels du canal est affichée
1. je peux saisir le prénom ou le nom d'un membre à ajouter dans une zone de texte
1. cette zone dispose d'une suggestion de saisie affichant les 10 premiers membres dont le nom ou le prénom contient ma saisie.


**Diagramme de séquence : liste des membres du canal**
@startuml
participant navigateur
participant vue 
participant controleur
participant dao
participant SGBD

navigateur -> controleur :GET MembreCanalServlet 
controleur --> vue: MembreCanal.jsp
vue -> navigateur: formulaire
navigateur -> controleur: POST MembreCanalServlet
controleur -> dao:  List<Personne> stagiaires
dao -> SGBD: select All
SGBD-> dao: tous les membres
dao -> controleur: les membres
controleur -> navigateur: affichage des membres
@enduml
![](http://www.plantuml.com/plantuml/png/TL5BJiGm3Dtd5Bx0S808LSC7pGR4IEK2fdLBa9DKiTFpaonG4yIieZo_Zvzy5iMasRFPokicjs5G2BYx5PLowk0z4tJ058Eco7zvCyRkFruUduqvJE4qD5AmbvSFU2F_cUW90_98QMTIC0tdL2GbthQyks_PJ06htM5kOOd9PqQNw6QcXUlx-5zebpdK9XRWrOdUNob938464CNLLNinPLvfjQ058QP9uO7PLE1NhZ4BC0duajQ8sctQSRz1MmoNnKrVk1BC3VzCOQu7D3y0)

**Diagramme de séquence : ajouter un membre au canal**

@startuml
participant navigateur
participant vue 
participant controleur
participant dao
participant SGBD
navigateur -> controleur: GET SaisirNomServlet
controleur -> controleur: vérifie saisie de noms
controleur --> vue: SaisirNom.jsp 
vue --> navigateur: formulaire de saisie de prenom et de nom
navigateur -> controleur: POST SaisirNomServlet
controleur -> dao: Personne personne = new ...;
dao -> SGBD: insérer le prenom et le nom dans la bdd
SGBD --> dao: nouveau membre ajouté
dao -> controleur: nouveau membre
controleur --> navigateur: MembreAjoute.jsp
@enduml

![](http://www.plantuml.com/plantuml/png/XP1TJiCm48JVVOgvG7E08511e3xn8uKBkFKMkRBNqTeEP-evUZ7iYYg97-0foUQRsTdPngGbPU_KM9xsO4VD2Qmd-wKJPLcDfqnO3Gw1amJNSaQ7rVUmUtfMioSs3mjbZztB9mPjevMtu0UIoL5ICz3Yq-KizcW9iMe8Xi31nvMYI4hOVhRjJd64AhFhlpbBZsCGdvssGZ1Bpr6es8BIxu8_3lXu7_wze7HIG98Oc0dZxUKUJD_ekkvE5QA2jQmUbcCvamHkcSHTanGlZd0QUsDKnR6vBU2G9z8PdlnU2FeKShgSgtMJkI6NOTk2Ng_4OxMYMgFQ4flitGy0)