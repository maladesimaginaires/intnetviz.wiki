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

Logiquement, une arête est **nl** une fois pour toutes, elle ne peut pas être **pl** avant d'avoir été **l**, et ne peut jamais devenir **nyl** après avoir été dans un autre état.

## Noeuds
Il existe quatre niveaux de noeuds:
* **not_yet_activated (nya)**
Le noeud existe mais n'a encore jamais été activé ou actif au step donné. Affichage = gris
* **previously_activated (pa)**
Le noeud a déjà été activé ou actif, mais ne l'est pas au step donné. Affichage = gris avec bordure bleue
* **activated (ad)**
Le noeud est activé au step donné mais n'est pas en train de parler. Affichage = bleu
* **active (ae)**
Le noeud est en train de parler au step donné. Affichage = orange

Pas besoin d'avoir un état "never_activated".
