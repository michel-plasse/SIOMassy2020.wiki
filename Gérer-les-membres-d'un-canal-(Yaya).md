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
Controleur -> Dao: CanalDao dao = ...;\nList membres =\n dao.getMembres(idCanal)
Controleur -> Vue: membresCanal.jsp
Vue -> Navigateur: liste des membres (prenom, nom)


== Ajouter un membre ==
Navigateur -> Controleur: POST ajouterMembreCanal\navec idCanal, idMembre
Controleur -> Controleur: vérifie idCanal et IdMembre ok
Controleur -> Dao: CanalDao dao = ...;\ndao.ajouterMembre(idCanal, idMembre);
Controleur -> Navigateur: redirect vers membresCanal?idCanal=...

== Supprimer un membre ==
Navigateur -> Controleur: POST supprimerMembreCanal\navec idCanal, idMembre
Controleur -> Controleur: vérifie idCanal et idMembre ok
Controleur -> Dao: CanalDao dao = ...;\ndao.supprimerMembre(idCanal, idMembre);
Controleur -> Navigateur: redirect vers membresCanal?idCanal=...
@enduml
</pre>

![](http://www.plantuml.com/plantuml/png/jP9DJiCm48NtFiKiMwda0Aa2HGKX97wGMh7gnYH3vHB_Q6pdJfo3Ys4dheABG1IfYsIScNbFpv-oi8wJyx9b9bHH2yELWmVUYIrtw2bhFti4ngeAxeHrID2Y1OdoXKAjAZQguEmSbbevqctuAk7cUhrVN7B5smlHzBKgYeADYuUoxkETnAj0IEk0oWca0yKLroNqyt229ZmL1D_vHiMOOy2DYiDYY-v-Q4sIxJGtZDSiixZ5pXeMkd4uNhA4DcA0vWk5YI5KMiuWlAQiPtMvqpx2yYfj_OxgwN6r1ZveXfnzX8tY7TPx4BDm68P7qNDmcsIWt_vCCKBB0as-fPZESxUC4c4Z26i77PBz-JU8h5RU61BoI5esgKx0I_oJLufqOc8BL8sNxIS0)