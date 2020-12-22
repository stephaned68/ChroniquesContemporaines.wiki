L'onglet **Capacités** de la fiche permet de renseigner les voies et capacités possédées par le personnage

## Capacités

![](https://i.imgur.com/pNRwNBx.png)

La grille peut basculer entre le mode édition (les noms et descriptions des capacités peuvent être modifiées) et le mode affichage (le contenu est affiché sous forme de texte non-modifiable) à l'aide de la case à cocher en haut à droite.

Pour chaque voie, la grille comporte : 
* Le nom de la voie (@{voieXnom}) où X est compris entre 1 et 9
* Pour chacun des 5 rangs : 
  * une case à cocher permet d'indiquer si la capacité est possédée (@{vXrY})
  * un champ d'édition ou d'affichage du nom et de la description de la capacité (@{voieX-Y})
  * dans les noms des attributs, X est le no de la voie (entre 1 et 9), et Y est le rang (entre 1 et 5)

## Jets de capacité

![](https://i.imgur.com/cXeT2mU.png)

Cette section est une liste répétable de jets de capacités comportant pour chaque entrée les champs suivants :
* Un bouton de jet de capacité (%{repeating_jetcapas_xxx_pjcapa})
* Le nom de la capacité (@{repeating_jetcapas_xxx_jetcapanom})
* Une case indiquant si la capacité est de type **Limitée (L)** (@{repeating_jetcapas_xxx_jetcapalim})
* Le nombre de dés à lancer (@{repeating_jetcapas_xxx_jetcapanbde})
* Le type de dé à lancer (@{repeating_jetcapas_xxx_jetcapade})
* Le type de lancer (@{repeating_jetcapas_xxx_jetcapatypjet}) à choisir entre N (jet normal), S (garder le meilleur dé sur plusieurs lancers), I (garder le moins bon dé sur plusieurs lancers), E (explosif, jet "ouvert" ou "sans limite")
* Un éventuel bonus / modificateur de caractéristique à ajouter (@{repeating_jetcapas_xxx_jetcapacarac}) : le niveau du personnage, un mod. de caractéristique "de base", un mod. de caractéristique "de test" (buffs de capacités inclus), un score d'attaque, voire afficher un popup au moment du jet pour demander quel bonus ajouter
* Un coefficient multiplicateur (@{repeating_jetcapas_xxx_jetcapacoeff}) permettant de prendre un compte une capacité donnant un bonus de +1 ou +2 par rang dans la voie
* Le numéro de la voie (@{repeating_jetcapas_xxx_jetcaparang}) dont le rang possédé est multiplié par le coefficient pour obetnir le bonus final
* Un bonus additionnel (@{repeating_jetcapas_xxx_jetcapadiv}) à ajouter au jet de capacité
* Le no de voie correspondant à cette capacité (@{repeating_jetcapas_xxx_jetcapavoieno}) qui permet de ramener des informations depuis la grille des capacités
* Le rang dans la voie correspondant à cette capacité (@{repeating_jetcapas_xxx_jetcapavoierang}) qui permet de ramener des informations depuis la grille des capacités
* Un intitulé de type "Compétence (CAR)" (@{repeating_jetcapas_xxx_jetcapatitre}) pouvant se substituer au titre du jet dans le chat
* La description de la capacité (@{repeating_jetcapas_xxx_jetcapadesc}) qui s'affiche dans le chat

## Traits

![](https://i.imgur.com/tAOwU0a.png)

Cette section est une liste répétable de traits apportés par les origines du personnage ou son type de profil, comportant pour chaque entrée les champs suivants :

* Un bouton (%{repeating_traits_xxx_pjtrait}) pour envoyer la description du trait dans le chat
* Un champ pour le nom du trait (@{repeating_traits_xxx_traitnom})
* Un champ permettant d'indiquer l'origine du trait (@{repeating_traits_xxx_traittype})
* Un champ pour la description complète du trait (@{repeating_traits_xxx_traitdesc})

## Buffs

![](https://i.imgur.com/LHEmMq6.png)

Cette section est une liste répétable de buffs/debuffs (bonus/malus) permanents ou circonstanciels s'appliquant à un ou plusieurs attributs et découlant de la possession d'une capacité spéciale (profil, peuple, etc...), comportant pour chaque entrée les champs suivants :

* Une case pour activer ou désactiver la prise en compte du buff (@{repeating_buffs_xxx_buffon}) 
* Un champ pour le nom du buff (@{repeating_buffs_xxx_buffnom}) 
* Un champ pour les attributs modifiés par le buff (@{repeating_buffs_xxx_buffmods}). Cette valeur doit être indiquée en respectant le format standard des [[modificateurs et buffs|Modificateurs-et-Buffs]]

![](https://i.imgur.com/WId0TNK.png)

Cette section non modifiable permet de récapituler les différents buffs s'appliquant aux différents attributs, avec le total de ces buffs