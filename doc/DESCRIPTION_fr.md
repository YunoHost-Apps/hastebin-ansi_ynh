Hastebin ANSI est un pastebin minimal sans compte : ouvrez la page, collez, partagez un lien court. Aucune base de données n'est nécessaire — les pastes sont des fichiers dans le répertoire de données de l'app.

C'est le fork Armbian du Hastebin classique, réécrit en Go, qui ajoute un vrai support des couleurs ANSI : collez une sortie de terminal contenant des séquences d'échappement de couleur et elles s'affichent en couleur dans le navigateur au lieu d'apparaître en vrac.

Il conserve l'API HTTP classique de Hastebin, les workflows du type `cat truc | curl -T - https://votre.domaine` fonctionnent donc toujours, et un mode "à usage unique" (delete-after) est disponible.
