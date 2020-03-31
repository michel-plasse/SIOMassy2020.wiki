**Tâche :**
En tant que membre, je peux demander à voir tous mes questionnaires déjà fait et passer des nouvelles questionnaires. En tant que formateur, je peux demander à voir tous les questionnaires fait par des stagiaires.

**Note :**
    * pour efficacité du IHM, il faut localiser les locations de tous les boutons relative a la sujet "Questionnaire" sur le meme page.  In effet, ça veut dire que "Créer une Evaluation" et "Lister les Evaluations" sont sur le même page pour un Formateur.  En place de "Créer une Evaluation", les stagiaires ont "Passer un Questionnaire"
    * Il faut consolider les mots cles: "Evaluation" vs "Questionnaire"

**Lister mes questionnaires :**
1. créer un méthode qui référencer le type de compte, stagiaire ou formateur
    * créer un column, "role_personne" dans le table "personne" pour vérifier le type de compte

2. créer un classe "montreQuestionnairesServlet.java"

3. implémenter des méthodes qui referencer les données dans le "Questionnaire" table du agriotes2020 dans "montreQuestionnairesServlet.java"
    * créer cette table si il n'y a pas deja crée

4. créer un JSP "montreQuestionnaires.jsp"


**Passer un questionnaire :**
1. creer un classe "passerQuestionnaireServlet.java"
    * recouperer les attributes crée par le "Questionnaire.java"/"Créer un Evaluation" action
2. creer un jsp et servlet s'appelle "passerQuestionnaire"
    * implémenter un form qui montre tous les sujets inpute par le formateur dans le "Questionnaire.jsp"



**Test d'acceptation** 

Lister mes questionnaires :
- En tant que stagiaire ou formateur, je arriver a le page du "Questionnaire" dans le DAO et je clique sur le bouton "Voir des Evaluations"
    * si l'utilisateur est un stagiaire, tous les questionnaires déjà fait sont affiché
        * à inclure; date_submission, date_acceptance 
    * si l'utilisateur est un formateur, les noms de tous le stagiaires sont affiché
        * le formateur peut clique sur le nom pour afficher les questionnaires disponible
            * à inclure; date_submission, date_acceptance

Passer un questionnaire : 
- En tant que stagiaire, je veux passer un questionnaire et je cliquer sur un button "Passer Un Evaluation" et je suis redirigé vers un page "passerQuestionnaire.jsp"
    * je peux entrer mes donnees dans le form trouvé sur la page
    * À fin de le questionnaire, je peux cliquer sur un bouton s'appelle "Soumettre"
    * cette action mis a jour le "Questionnaire" table dans le base a donnees

