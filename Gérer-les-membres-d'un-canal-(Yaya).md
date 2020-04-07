# En tant que créateur d'un canal, je peux gérer ses membres, si bien que j'ai la main dessus" (ou "que la gestion est décentralisée"). 
## Tests fonctionnels
1. la liste des membres actuels du canal est affichée
1. je peux saisir le prénom ou le nom d'un membre à ajouter dans une zone de texte
1. cette zone dispose d'une suggestion de saisie affichant les 10 premiers membres dont le nom ou le prénom contient ma saisie.


**Diagramme de séquence : liste des membres du canal**
<pre>
@startuml
participant Navigateur
participant Vue 

== Lister les membres ==
Navigateur -> Controleur: GET membresCanal?idCanal=...
Controleur -> Controleur: vérifie idCanal entier
Controleur -> Dao: CanalDao dao = ...;\nList<Personne> membres =\n dao.getMembres(idCanal)
Controleur -> Vue: membresCanal.jsp
Vue -> Navigateur: liste des membres (prenom, nom)


== Ajouter un membre ==
Navigateur -> Controleur: POST ajouterMembreACanal\navec idCanal, idMembre
Controleur -> Controleur: vérifie idCanal et IdMembre ok
Controleur -> Dao: CanalDao dao = ...;\ndao.ajouterMembre(idCanal, idMembre);
Controleur -> Navigateur: redirect vers membresCanal?idCanal=...
@enduml
</pre>

![](http://www.plantuml.com/plantuml/png/bP9VJeH03CRVvnHzX6Jb06n6TxCQO-8V4pS-yJ92tSmACwGKxkGvl9WTO8DWDFe0dMdxDT_yqat3XhYjIbLBjBcjZMEuDvqz6CQMPkdd5a4fhU7MDem49JPGOVL24hLMamhEpc7d7PClvPR2zTN-rBWppfGNjkYZJf94JOrBMVVnJlRL8epjW8ujqa9nQNmAVLrEKCYdGUQkCnTiJWOp5uh90VbkI4NZs7WnK9wPpkmcnwPMaWt5wP4fb04355yeH3MXyzKAv1UhdjNswDi0gtLZr--e7X-Uzc06pU1pstl8dEamFv5OoM6e_WiVmyqe0__sPuo1sinHzCr5l9vFcs4YB2nXpj0XDJ_lmGPT8Olu2G00)