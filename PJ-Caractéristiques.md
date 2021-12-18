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

### Armes / Attaques

![](https://i.imgur.com/OCSws5a.png)

Cette section est une liste répétable d'attaques (armes, sorts) comportant pour chaque entrée les champs suivants :  
* Un bouton de jet d'attaque (%{repeating_armes_xxx_pjatk}) 
* Le nom de l'arme (@{repeating_armes_xxx_armenom}) 
* Une case permettant d'indiquer si cette attaque fait l'objet d'un jet pour toucher (@{repeating_armes_xxx_armeatt}) 
* Le score d'attaque à utiliser (@{repeating_armes_xxx_armeatk}) 
* Un éventuel bonus permanent conféré par une capacité spéciale (@{repeating_armes_xxx_armeatkdiv}) 
* La seuil de réussite critique de l'attaque (@{repeating_armes_xxx_armecrit}) 
* Une case permettant d'indiquer si cette attaque fait l'objet d'un jet de dommages (@{repeating_armes_xxx_armedmg}) 
* Le nombre de dés de dommages de l'arme (@{repeating_armes_xxx_armedmnbde}) 
* Le type (nombre de faces) du dé de dommages (@{repeating_armes_xxx_armedmde}) 
* Le bonus de caractéristique à appliquer aux dommages, s'il y a lieu (@{repeating_armes_xxx_armedmcar}) 
* Un éventuel bonus permanent conféré par une capacité spéciale (@{repeating_armes_xxx_armedmdiv}) 
* La portée optimale de l'arme (@{repeating_armes_xxx_armeportee}) 
* Un effet spécial propre à l'arme ou l'attaque (@{repeating_armes_xxx_armespec}) 
* Une case permettant d'indiquer si cette attaque n'est possible qu'en action limitée (@{repeating_armes_xxx_armelim}) 
* Le nom spécifique de ce jet d'attaque (@{repeating_armes_xxx_armejetn}) 
  * Ce nom d'attaque remplace le nom de l'arme
* Le type de jet de dé (@{repeating_armes_xxx_armejetd}) 
  * Normal (d20), Risque (d12), Handicap (pire de deux d20), Expert (meilleur de deux d20)
* Le seuil d'incident de tir (@{repeating_armes_xxx_armeinct}) 
* Le type de dommages de l'arme (@{repeating_armes_xxx_armedmtype}) 
* Une option de relance du ou des dés de dommages (@{repeating_armes_xxx_armedmrel}) 
  * Il est possible de ne relancer les dés de DM qu'une seule fois, ou autant de fois que nécessaire pour ne plus avoir de résultat trop faible
* La valeur de dé déclenchant la relance du dé (@{repeating_armes_xxx_armedmvrel}) 
* Un deuxième dé de dommage, s'il y a lieu (@{repeating_armes_xxx_armedm2_de}) 
* Le type de dommages secondaires de l'arme (@{repeating_armes_xxx_armedm2_desc}) 

### Modificateurs d'Attaque et de Dommages

Ces deux sections sont des listes répétables de modificateurs circonstanciels pouvant ou pas s'appliquer à certaines attaques.  
Le joueur doit cocher les cases correspondantes aux modificateurs à appliquer pour une attaque donnée avant d'effectuer le jet.  
Chaque entrée comporte les champs suivants : 
* Une case à cocher permettant d'activer ou désactiver le modificateur (@{repeating_modatk_xxx_modatkon} ou @{repeating_modatk_xxx_moddmon} )
* La description du modificateur (@{repeating_modatk_xxx_modatknom} ou (@{repeating_modatk_xxx_moddmnom}))
* La valeur à appliquer au jet d'attaque ou de dommages (@{repeating_modatk_xxx_modatkval} ou (@{repeating_modatk_xxx_moddmval})).  
Cette valeur doit être indiquée en respectant le format standard des [[modificateurs et buffs|Modificateurs-et-Buffs]]. Pour les modificateurs de dommages sous forme de jets de dés, indiquer simplement le nombre et le type de dés à lancer (ex : +1d4, +2d6)