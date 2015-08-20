### Récapitulatif des états des noeuds et des arêtes 
[Discussion du jeudi 20 août 2015]

## Arêtes
Il existe quatre niveaux d'arêtes:
* **never_live (nl)**
Il n'y a jamais d'arête entre les noeuds concernés. Affichage = rien
* **not_yet_live (nyl)**
Une arête existe entre les noeuds concernés mais n'a pas encore été affichée au step donné. Affichage = gris
* **previously_live (pl)**
Une arête a déjà existé entre les noeuds concernés mais n'est pas active au step donné. Affichage = bleu
* **live (l)**
Une arête existe entre les noeuds concernés et est activée au step donné. Affichage = orange

## Noeuds
Il existe quatre niveaux de noeuds:
* **not_yet_activated (nya)**
* **previously_activated (pa)**
* **activated (ad)**
* **active (ae)**

Pas besoin d'avoir un état "never_activated".
