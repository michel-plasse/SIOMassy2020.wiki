# Créer un sondage (Eskander)

En tant que membre, je peux créer un* sondage, si bien que je peux faire le point sur une situation.

## Tests d'acceptation

Je dois saisir l'objet du sondage (question posée), la note maximale, la date butoir pour la réponse, et la liste des membres à sonder.

La date butoir est postérieure à l'instant présent.

Je peux ajouter un membre à sonder par suggestion de saisie sur son prénom ou son nom.

Une fois créé, le sondage apparaît dans la liste de mes sondages.

## Diagramme de séquence

![CreerSondage](https://user-images.githubusercontent.com/58818724/81148845-52bca480-8f7d-11ea-87ac-39937a5e9640.png)

# Lister mes sondages

En tant que membre, je peux lister soit mes sondages crées soit mes sondages affectés, si bien que j'ai une sorte de tableau de bord.

## Tests d'acceptation

La liste de sondages crées affiche pour chaque sondage la question, la date butoir, le nombre de réponses, le nombre de réponse attendues, et le résultat moyen.

La liste de sondages affectés affiche pour chaque sondage le nom du créateur, la question, la date butoir et la note à saisir.

La moyenne est calculée sur le nombre de réponses exprimées.

La liste est triée du plus récent sondage au plus ancien.

## Diagramme de séquence

![lister sondages](https://user-images.githubusercontent.com/58818724/81151302-26a32280-8f81-11ea-873a-f9c651319b10.png)

# Répondre à un sondage

En tant que membre, je peux répondre à un sondage, si bien que les résultats en sont obtenus en temps réel.

## Tests d'acceptation

Je dois faire partie des membres à sonder pour ce sondage.

L'instant présent doit être antérieur à la date butoir du sondage.

La question du sondage est affichée.

Je dois saisir une note entre 0 et le maximum prévu par le sondage.

L'instant où je valide ma réponse est enregistré automatiquement.

## Diagramme de séquence