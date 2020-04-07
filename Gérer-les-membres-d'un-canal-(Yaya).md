# En tant que créateur d'un canal, je peux gérer ses membres, si bien que j'ai la main dessus" (ou "que la gestion est décentralisée"). 
## Tests fonctionnels
1. la liste des membres actuels du canal est affichée
1. je peux saisir le prénom ou le nom d'un membre à ajouter dans une zone de texte
1. cette zone dispose d'une suggestion de saisie affichant les 10 premiers membres dont le nom ou le prénom contient ma saisie.


**Diagramme de séquence : liste des membres du canal**
1. @startuml
1. participant navigateur
1. participant vue 
1. participant controleur
1. participant dao
1. participant SGBD

1. navigateur -> controleur :GET MembreCanalServlet 
1. controleur --> vue: MembreCanal.jsp
1. vue -> navigateur: formulaire
1. navigateur -> controleur: POST MembreCanalServlet
1. controleur -> dao:  List<Personne> stagiaires
1. dao -> SGBD: select All
1. SGBD-> dao: tous les membres
1. dao -> controleur: les membres
1. controleur -> navigateur: affichage des membres
1. @enduml
![](http://www.plantuml.com/plantuml/png/TL5BJiGm3Dtd5Bx0S808LSC7pGR4IEK2fdLBa9DKiTFpaonG4yIieZo_Zvzy5iMasRFPokicjs5G2BYx5PLowk0z4tJ058Eco7zvCyRkFruUduqvJE4qD5AmbvSFU2F_cUW90_98QMTIC0tdL2GbthQyks_PJ06htM5kOOd9PqQNw6QcXUlx-5zebpdK9XRWrOdUNob938464CNLLNinPLvfjQ058QP9uO7PLE1NhZ4BC0duajQ8sctQSRz1MmoNnKrVk1BC3VzCOQu7D3y0)

**Diagramme de séquence : ajouter un membre au canal**

1. @startuml
1. participant navigateur
1. participant vue 
1. participant controleur
1. participant dao
1. participant SGBD
1. navigateur -> controleur: GET SaisirNomServlet
1. controleur -> controleur: vérifie saisie de noms
1. controleur --> vue: SaisirNom.jsp 
1. vue --> navigateur: formulaire de saisie de prenom et de nom
1. navigateur -> controleur: POST SaisirNomServlet
1. controleur -> dao: Personne personne = new ...;
1. dao -> SGBD: insérer le prenom et le nom dans la bdd
1. SGBD --> dao: nouveau membre ajouté
1. dao -> controleur: nouveau membre
1. controleur --> navigateur: MembreAjoute.jsp
1. @enduml

![](http://www.plantuml.com/plantuml/png/XP1TJiCm48JVVOgvG7E08511e3xn8uKBkFKMkRBNqTeEP-evUZ7iYYg97-0foUQRsTdPngGbPU_KM9xsO4VD2Qmd-wKJPLcDfqnO3Gw1amJNSaQ7rVUmUtfMioSs3mjbZztB9mPjevMtu0UIoL5ICz3Yq-KizcW9iMe8Xi31nvMYI4hOVhRjJd64AhFhlpbBZsCGdvssGZ1Bpr6es8BIxu8_3lXu7_wze7HIG98Oc0dZxUKUJD_ekkvE5QA2jQmUbcCvamHkcSHTanGlZd0QUsDKnR6vBU2G9z8PdlnU2FeKShgSgtMJkI6NOTk2Ng_4OxMYMgFQ4flitGy0)