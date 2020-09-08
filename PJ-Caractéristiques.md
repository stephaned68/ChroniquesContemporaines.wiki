L'onglet **Caractéristiques** de la fiche de PJ permet d'indiquer les attributs de base du personnage

![Caracs PJ](https://i.imgur.com/Xq4nLzq.png)

### Caractéristiques

![](https://i.imgur.com/6xepse2.png)

*Chaque caractéristique possède une abréviation utilisée dans le nommage des attributs qui lui sont liés : FOR, DEX, CON, INT, PER, CHA*  

Les six caractéristiques comportent : 
* Un bouton permettant de réaliser un jet (%{jet_xxx})
* Un sélecteur pour le type de jet réalisé (normal, supérieur/héroïque, supérieur+héroïque) (@{XXX_SUP})
* La valeur de la caractéristique (@{FORCE}, @{DEXTERITE}, @{CONSTITUTION}, @{INTELLIGENCE}, @{PERCEPTION}, @{CHARISME})
* Le **Mod**ificateur associé calculé automatiquement (@{XXX})
* Un éventuel bonus/malus procuré par une ou plusieurs capacités spéciales ou par une condition préjudiciable (@{XXX_BONUS})
* Le score de **Test** calculé automatiquement par la somme des deux valeurs précédentes (@{XXX_TEST}). C'est ce bonus qui est ajouté au jet de dé lorsqu'on presse le bouton.  

### Combat

![](https://i.imgur.com/Q0RFNKr.png)

L'aspect de cette section peut varier en fonction des options de base spécifiées dans l'onglet [[Configuration|PJ-Configuration]]

*Chaque score d'attaque possède une abréviation utilisée dans le nommage des attributs qui lui sont liés : CAC (Attaque au Contact), TIR (Attaque à Distance), MEN (Attaque Mentale), MAG (Attaque Magique), PIL (Pilotage - pour CO Bitume)*  

Les différentes attaques comportent :  
* Un bouton permettant de réaliser un jet
* Le score de base de l'attaque (@{ATKXXX_BASE})
* Le modificateur de caractéristique utilisé dans ce type d'attaque (@{ATKXXX_CARAC})
* Un éventuel bonus/malus procuré par une ou plusieurs capacités spéciales ou par une condition préjudiciable (@{ATKXXX_DIV})
* Le score d'attaque final, calculé automatiquement par la somme des trois précédents (@{ATKXXX})  

La ligne Initiative comporte :  
* Un bouton permettant de réaliser un jet (%{jet_init})
* Un bouton permettant de réduire le score d'initiatibe (%{next_init}), utilisé en univers Cyberpunk uniquement
* Le score de base de l'Initiative (@{INIT_CARAC})
* Un éventuel bonus/malus procuré par une ou plusieurs capacités spéciales ou par une condition préjudiciable (@{INIT_DIV})
* Le score d'Initiative final, calculé automatiquement par la somme des deux précédents (@{INIT})  

### Vitalité

L'aspect de cette section peut varier en fonction des options de base spécifiées dans l'onglet [[Configuration|PJ-Configuration]]

![](https://i.imgur.com/QuqDVRF.png)

* Dé de Vie (@{DV}) : L'intitule DV est cliquable et permet de faire progresser les Points de Vie lors d'un gain de niveau
* Points de Vie : valeurs courante et maximum (@{PV|max})
* Dommages Temporaires (@{DMTEMP})
* Blessure Grave (@{SEUILBG)}
* Points de Récupération : valeurs courante et maximum (@{PR|max})
  * Le bouton PR (%{jet_pr}) permet de lancer un jet de récupération dans le chat
* Points de Chance : valeurs courante et maximum (@{PC|max})
  * En fonction de l'univers de jeu sélectionné dans l'onglet [[Configuration|PJ-Configuration]], le nom de cette zone peut varier (Chance, Choc, Cash, Style)
  * Le bouton PC (%jet_pc}) permet d'afficher dans le chat les conséquences de la dépense d'un tel point
* Points de Mana  valeurs courante et maximum (@{PM|max})

### Défense

![](https://i.imgur.com/bxbCoaz.png)

La valeur totale (@{DEF}) est calculée par la somme des différentes valeurs énumérées dans cette section : 
* 10 (valeur de base)  
* Armure (@{DEFARMURE}) : Bonus de protection apporté par l'armure
* Armure portée (@{DEFARMUREON}) : Selon l'état de cette case, le bonus de protection de l'armure est compté ou non dans le calcul de la DEFense
* Bonus de DEXtérité (@{DEFCAR})
* Un éventuel bonus/malus procuré par une ou plusieurs capacités spéciales ou par une condition préjudiciable ({@DEFDIV})
* Action défensive choisie pour le round de combat en cours (@{DEFACT})  

La case armure portée permet également d'appliquer le malus d'armure (@{DEFARMUREMALUS}) ou pas aux jets de DEX et d'Initiative

Le champ RD (@{RDS}) permet de rentrer les différentes valeurs de Réduction de Dommages dont bénéficie le personnage

### Etats préjudiciables 

![](https://i.imgur.com/FIYTi3U.png)

Cette section permet d'influer sur les possibilité d'action du personnage :  
* Les options Normal et Affaibli (@{ETATDE}) modifient tous les jets de dés de la fiche (lancer d20 ou d12)
* L'option Poisse (@{POISSE}) modifie également tous les jets de dés (lancer deux d20 et prendre le moins élevé)
* Cliquer sur un état préjudiciable pour l'activer ou le désactiver, les malus correspondants sont automatiquement appliqués aux divers attributs du personnage
