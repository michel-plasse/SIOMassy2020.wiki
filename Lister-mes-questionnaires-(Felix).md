# Lister mes questionnaires (Felix)
## Formateur
En tant que formateur, je peux lister mes questionnaires, si bien que je peux voir leurs résultats et ainsi obtenir un retour sur le sujet traité.
### Tests d'acceptation
1. Chaque questionnaire indique le titre, la date de création, la durée, le nombre de stagiaires l'ayant passé et la moyenne des résultats qu'ils ont obtenu.
1. Par défaut, ils sont triés par date, du plus récent au plus ancien.
1. Un clic sur un questionnaire affiche son détail, à droite de la page, et met la ligne en exergue.
1. (à faire dans un deuxième temps) Le détail affiche la liste des résultats par question : texte de la question, réponse(s) correctes attendues, nombre de bonnes réponses données, nombre de réponses données.

### Diagramme de séquence
![Diagramme de séquence questionnaires du formateur](https://github.com/michel-plasse/SIOMassy2020/blob/master/doc/questionnairesFormateurSeq.png)
<pre>
@startuml
participant Navigateur
participant JavaScript
participant Vue

== Afficher l'IHM ==
Navigateur -> Controleur: GET /chat
Controleur -> Dao: CanalDao dao = ..;\nList<Canal> canaux = dao.getAll();
Controleur -> Vue: chat.jsp
Vue -> Navigateur: à gauche, les canaux\nà droite, message d'accueil

== Afficher un canal ==
Navigateur -> JavaScript: clic sur un canal
JavaScript -> Navigateur: setCanal()
JavaScript -> Controleur: GET /canal?idCanal=...
Controleur -> Controleur: vérifie idCanal est correct
Controleur -> Dao: CanalDao dao = ...;List<Message> messages =\ndao.getMessages(idCanal);
Controleur -> Vue: canal.jsp
Vue -> JavaScript: JSON
JavaScript -> Navigateur: rend le JSON

== Créer un canal ===
Navigateur -> Controleur: GET /creerCanal
Controleur -> Vue: creationCanal.jsp
Vue -> Navigateur: formulaire vierge
Navigateur -> Controleur: POST /creerCanal
Controleur -> Controleur: vérifie saisie
Controleur -> Dao: Canal canal = new ...;\nCanalDao dao = ...;\ndao.insert(canal);
Dao -> SGBD: INSERT ...
SGBD -> Dao: SELECT * FROM ...
Model -> Controleur: List<Canal> canaux = new ArrayList<Canal>();
Controleur -> Vue: canaux.jsp
Vue -> Navigateur: List canaux
Navigateur -> Vue: Selection Canal
Vue -> Controleur: formulaireMessage.jsp
Controleur -> Dao: Message message = new ...;\nMessageDao dao = ...;\ndao.insert(message);
Dao -> SGBD: INSERT ...
SGBD -> Dao: SELECT * FROM ...
Model -> Controleur: List<Message> messages = new ArrayList<Message>();
Controleur -> Vue: message.jsp
Vue -> Navigateur: List message
@enduml
</pre>

# Stagiaire
En tant que stagiaire, je peux lister mes questionnaires, si bien que je peux voir mes résultats à ceux déjà passés et passer les nouveaux disponibles.

### Tests d'acceptation
1. Les questionnaires à passer ou en cours sont affichés dans un bloc en haut.
   1. Chacun indique le titre, la date de création, la durée, et un bouton pour le passer/le reprendre.
   1. Un clic sur le bouton "passer" affiche la page de passage du questionnaire.
1. Les questionnaires passés sont affichés dans un bloc en-dessous de ceux à passer.
   1. Chacun indique le titre, la date de passage, ma note, ainsi que les notes la plus basse, moyenne, la plus haute de tous les stagiaires l'ayant passé.
   1. Un clic sur un questionnaire affiche son détail, à droite de la page, et met la ligne en exergue.
   1. Le détail affiche la liste des questions, avec les options.
   1. Mon choix est indiqué par une icône.
   1. Les réponses correctes sont mises en évidence (en vert par exemple).
1. dans les deux blocs, par défaut, les éléments sont triés par date, du plus récent au plus ancien.

### Diagramme de séquence
(je te laisse le soin de l'écrire)

## Implémentation
La couche JavaScript envoie un appel vers le contrôleur via Ajax. Nous pouvons utiliser jQuery pour cela.
