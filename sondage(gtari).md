> # Tests d'acceptation :
1. Uniquement les utilisateurs peuvent répondre a ce sondage
2. Donner une note d’appréciation entre 0 et 3 sur une liste de questions liés à l'applications
3. je peux changer ma réponse autant de fois que je veux du moment que j'ai pas encore cliqué sur valider.
4. Je ne peux répondre aux sondages qu'une fois
5. La date et l'heure du sondage sont ceux enregistrés aux moment ou j'ai valider.
6. Mes réponses sont ajoutés à la liste des sondages
# DIAGRAMME DE SEQUENCE:
@startuml
participant Navigateur
participant Vue
participant Controleur
participant Modèle

Navigateur -> Controleur: GET /donnerLesNotes
Controleur -> Vue: donnerLesNotes.jsp
Vue -> Navigateur: formulaire
Navigateur -> Controleur: POST /donnerLesNotes
Controleur -> Modèle: NotesDao dao = new NotesDao();\n dao.insert(notes)
Modèle -> Controleur:
Controleur -> Navigateur: redirection
Navigateur -> Controleur: GET notes\n(toutes les notes par date de parution)
@enduml

http://www.plantuml.com/plantuml/png/XL2nJWCn3Dtp5Hxl1if-25G940iK911JbwWnA2Xddnm7Ved_uCTmJXL7EhI35UUzv_SihxDwqJ8cDzaRTt7ofB3nd_7TAnPfuDU2pV-QIONJeUo1myztGkSM6pYx-gSUuExs1Su34w7SOzwmOdOBNzMMDK2hM7taoHbUwSLwW3UMiIGV1OyaFZq-duhSxpt0JDvuXc1r2OHVVr3NNsofugj86KKxgaJlzhC7gKr0kxHWY88xZKmdxZGdRAbJBjP0ifeXi9j3i348MFjIlNgtHWfbJBy0


