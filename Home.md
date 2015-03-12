##Notre fil conducteur dans un tout premier temps :

1. Choisir le texte d'une pièce de théâtre.
1. Le décomposer par acte, scène et réplique.
1. Créer un tableau avec une ligne par réplique. En colonne : ID, nom_de_la_piece, acte, scene, locuteur, texte.
1. Créer une matrice avec en ligne les personnages et en colonnes les scènes du livre (dans un second temps, il faudra le faire par réplique dans le cas où un personnage quitte la scène). Noter dans le tableau si le personnage y apparait ou pas.
1. Croiser le tableau avec la matrice pour générer un réseau : un locuteur va s'adresser aux autres personnages présents dans la même scène/réplique. Dans ce cas on crée un arc.
1. L'étape précédente nous fournit un réseau : choisir si lui donner une disposition fixe ou dynamique (avec réseau global en transparence ?)
1. Les répliques définissent l'échelle du temps : une réplique, un pas de temps. La mission va être de décomposer le réseau en autant d'étapes qu'il y a des arêtes. Un slider (TELLEMENT DH !) permettra de dérouler/enrouler le réseau, réplique par réplique, donc échange par échange.