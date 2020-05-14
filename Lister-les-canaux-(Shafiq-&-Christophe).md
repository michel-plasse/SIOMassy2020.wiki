# Afficher le chat
En tant que membre, je peux afficher le chat, si bien que je peux le suivre et y participer.
## Tests d'acceptation
1. La liste des canaux est affichée à gauche
1. Le contenu du canal sélectionné est affiché à droite.

### Tests de "Lister les canaux"
1. La liste des canaux affiche le nom de chacun.
1. Ils sont triés par ordre alphabétique.
1. Je peux sélectionner un canal en double cliquant sur son nom.
1. Si un canal est sélectionné, son nom est mis en exergue, et lui seul l'est.
1. Si je sélectionne un canal, je deviens connecté à ce canal.
1. Les membres connectés sur le canal sélectionné (s'il y en a un) sont affichés en détail de ce canal.
1. Chaque membre affiche ses prénom et nom.

### Tests de "Afficher un canal"
1. Le contenu du canal liste ses messages.
1. Chaque message indique l'auteur (prenom/nom), la date et le contenu du message.
1. Ils sont triés du plus ancien au plus récent.
1. La liste se met à jour automatiquement toutes les dix secondes [ou autre, à vous de voir].

### Tests de "Poster un message"
1. Je peux à tout moment poster un message textuel en l'écrivant.
1. Je le valide en tapant Ctrl-entrée.
1. Il apparait alors dans la liste des messages du canal.


## Diagramme de sequence 
![Diagrammes de séquence](https://github.com/michel-plasse/SIOMassy2020/blob/master/doc/diagramme%20sequence%20chat.png)

### Texte du diagramme : 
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
Controleur -> Dao: CanalDao dao = ...;List messages =\ndao.getMessages(idCanal);
Controleur -> Vue: canal.jsp
Vue -> JavaScript: HTML qui ira\ndans le div de droite
JavaScript -> Navigateur: affiche ce HTML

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