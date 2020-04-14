# Créer un sondage (Eskander)
En tant que membre, je peux créer un sondage, si bien que je peux faire le point sur une situation.

## Tests d'acceptation
1. Je dois saisir l'objet du sondage (question posée), la note maximum permise (10 par exemple, ou 1 pour une réponse oui/non), la date butoir pour la réponse, et la liste des membres à sonder.
1. La date butoir est postérieure à l'instant présent.
1. Je peux ajouter un membre à sonder par suggestion de saisie sur son prénom ou son nom.
1. Je peux ajouter tous les membres d'une session de formation, à choisir dans une liste déroulante.
1. La liste déroulante contient les sessions actuellement en cours.
1. Une fois créé, le sondage apparait dans la liste de mes sondages.

## Diagramme de séquence

***
# Lister mes sondages
En tant que membre, je peux lister mes sondages, si bien que j'ai une sorte de tableau de bord.
## Tests d'acceptation
1. La liste affiche pour chaque sondage la question, la date, le nombre de réponses, le nombre de réponse attendues, et le résultat moyen.
1. La moyenne est calculée sur le nombre de réponses exprimées.
1. Pour les sondages oui/non, elle affiche la proportion de oui et de non.
1. La liste est triée du plus récent sondage au plus ancien.

***
# Répondre à un sondage
En tant que membre, je peux répondre à un sondage, si bien que les résultats en sont obtenus en temps réel.

## Tests d'acceptation
1. Je dois faire partie des membres à sonder pour ce sondage.
1. L'instant présent doit être antérieur à la date butoir du sondage.
1. La question du sondage est affichée.
1. Je dois saisir une note entre 0 et le maximum prévu par le sondage.
1. Si le maximum est 1, le sondage me donne le choix entre non (0) et oui (1).
1. L'instant où je valide ma réponse est enregistré automatiquement.

## Diagramme de séquence
Mettre ici l'image générée par plantuml, et sauvée puis commitée et pushée dans github.
<pre>
Ce code est biensûr à revoir
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /donnerLesNotes
Controleur -> Vue: donnerLesNotes.jsp
Vue -> Navigateur: formulaire
Navigateur -> Controleur: POST /donnerLesNotes
Controleur -> Modèle: NotesDao dao = new NotesDao();\n dao.insert(notes)
Modèle -> Controleur:
Controleur -> Navigateur: redirection
Navigateur -> Controleur: GET notes\n(toutes les notes par date de parution)
@enduml
</pre>

