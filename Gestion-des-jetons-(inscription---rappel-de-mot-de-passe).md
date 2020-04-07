# Gestion des jetons (inscription + rappel de mot de passe)

On utilise un jeton pour être sûr de l'identité de l'utilisateur : l'application génère un jeton, le stocke dans le tableau personne, envoie un mail avec ce jeton. L'utilisateur reçoit alors un lien avec ce jeton, si bien que l'action visée (inscription ou rappel de mot de passe) ne peut être effectuée que par l'utilisateur ayant aççès à la boite email associée.

Ex de séquence :
1. Demande d'inscription d'un utilisateur
1. Le serveur crée un jeton, l'associe à un objet personne et stocke le tout dans la base de données. La ligne aura alors une date_butoir_jeton à now() + interval 1 day. La date_inscription sera à NULL.
1. Le serveur envoie un mail avec un lien contenant le jeton.
1. L'utilisateur clique sur le lien.
1. Le serveur tente de mettre à jour la BD en faisant SET date_inscription = NOW(), date_butoir_jeton = NULL WHERE jeton = ?

