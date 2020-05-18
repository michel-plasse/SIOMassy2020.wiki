# Lister les projets d'une promotion
En tant que membre, je peux lister les projets d'une promotion, si bien que je vois en un coup d'oeil son activité

## Tests d'acceptation :
1. Les projets sont listés en trois blocs : ceux en cours, ceux à venir et ceux passés.
2. Chaque bloc affiche pour chaque projet : nom, date de début et date de fin, nom du formateur ayant créé le projet
3. Un clic sur un projet affiche la page de détail de ce projet
4. Dans chaque bloc, les projets sont triés par ordre alphabétique du nom.
5. Un clic sur le formateur affiche la page du formateur [mais cette dernière fonctionnalité n'a pas été attribuée à qui que ce soit].

@startuml <br>
participant Navigateur  
participant Vue

Navigateur -> Controleur: GET /projets
Controleur -> Dao: ProjetDao dao = ...\nList<Projet> projets =\ndao.getProjetsEnCours();
Controleur -> Vue: projets.jsp
Vue -> Navigateur: détail des projets
@enduml

![](file:///C:/Users/ricar/OneDrive/Bureau/listerProjets.png)