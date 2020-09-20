Les buffs aux attributs sont inscrits sous une forme textuelle mais répondant à un format précis :  
`attribut : valeur du buff`  

Si le même buff peut affecter plusieurs attributs en même temps, une virgule doit séparer chaque attribut affecté :  
`attribut : valeur du buff, attribut : valeur du buff`  

Les noms des attributs peuvent être indiqués dans n'importe quelle casse. Certains ont des alias permettant d'améliorer la lisibilité :
- **for, dex, con, int, per, cha**
- **atc, atkcac, cac, contact** : attaque au contact
- **atd, atktir, cad, distance, tir** : attaque à distance
- **atkmag, mag, magie, magique** : attaque magique
- **atkmen, men, mental, mentale** : attaque mentale
- **atkpil, pil, pilotage** : pilotage (Bitume)
- **init, initiative : initiative**
- **def** : défense

Les valeurs des buffs ou les modificateurs aux attaques / dégâts peuvent être exprimées de différentes façons : 
- Elles peuvent être une valeur fixe  
ex : _(Malingre)_ FOR : **-1**
- Elles peuvent être une référence à un attribut  
ex : _(Vue perçante)_ ATD : **+[PER]** pour utiliser le mod. de PERception comme buff
- Elles peuvent être une référence à un rang dans une voie
  - Soit en utilisant les attributs RANG\_VOIEx  
ex : _(Pilote émérite)_ PIL : **+[RANG_VOIE1]**
  - Soit en utilisant le nom de la voie tel qu'il a été entré dans l'onglet Capacités  
ex : _(Pilote émérite)_ PIL : **[rang Pilotage]** pour un bonus de +1 par rang dans la voie  
ex : _(Discrétion)_ INIT : **2[rang Furtivité]** pour un bonus de +2 par rang dans la voie
- Elles peuvent être une formule mathématique mettant en oeuvre plusieurs attributs  
ex _(Tenue de combat)_ DEF : **+[RANG_VOIE1*DEFARMUREON]**
