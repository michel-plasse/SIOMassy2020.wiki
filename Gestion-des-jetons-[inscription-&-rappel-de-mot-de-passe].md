# Gestion des jetons (inscription & rappel de mot de passe)

On utilise un jeton pour être sûr de l'identité de l'utilisateur : l'application génère un jeton, le stocke dans le tableau personne, envoie un mail avec ce jeton. L'utilisateur reçoit alors un lien avec ce jeton, si bien que l'action visée (inscription ou rappel de mot de passe) ne peut être effectuée que par l'utilisateur ayant aççès à la boite email associée.

## Séquence pour l'inscription :
1. Demande d'inscription d'un utilisateur
1. Le serveur crée un jeton, l'associe à un objet personne et stocke le tout dans la base de données. La ligne aura alors une date_butoir_jeton à NOW() + INTERVAL 1 DAY. La date_inscription sera à NULL.
1. Le serveur envoie un mail avec un lien contenant le jeton.
1. L'utilisateur clique sur le lien.
1. Le serveur tente de mettre à jour la BD en faisant SET date_inscription = NOW(), date_butoir_jeton = NULL WHERE jeton = ?

## Séquence pour le rappel de mot de passe :
1. L'utilisateur demande à renouveler (rappeler) son mot de passe.
1. Le serveur, en récupérant l'adresse email, crée un jeton et une date_butoir_jeton à NOW() + INTERVAL 1 DAY, en s'assurant que date_inscription n'est pas NULL (sinon, l'utilisateur n'est pas validé et ne peut changer son mot de passe).
1. Le serveur envoie un mail avec un lien contenant le jeton.
1. L'utilisateur clique sur le lien.
1. Le serveur, après avoir vérifié que le motde passe et sa confirmation sont identiques, tente de mettre à jour la BD en faisant SET mdp = ?, date_butoir_jeton = NULL WHERE jeton = ?