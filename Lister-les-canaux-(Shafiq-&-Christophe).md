lister les canaux
- affichage du canal + image dans la barre latéral à condition que l'inscription soit validé
- notification d'un message non lu à coté du non du destinataire
- affichage en gras du canal sélectionné par l'utilisateur
-

 - créer icone pièce jointe permettant de 
d’accéder aux fichiers PDF et image de l'ordinateur
- sélectionner fichier
- valider
- appuyer sur bouton d'envoi
- valider envoi
- affichage du fichier dans la fenêtre de dialogue
- récupération et sauvegarde du fichier.

éditer un texte 

- être connecté
- saisi du texte dans la fenêtre d'envoi
- valider saisie
-affichage du texte saisi dans la fenêtre de dialogue avec nom de l’utilisateur +image + date + heure + éventuel pièce jointe


# Diagramme de sequence 
## URL Photo : https://github.com/michel-plasse/SIOMassy2020/blob/master/doc/tchat.png

## TEXT diagramme : 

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