# Apocalypse City — scénario et plan de progression

## Concept

**Titre de travail : Pokémon — La Dernière Enceinte**

La région a été coupée du monde après l'apparition d'une anomalie météorologique et magnétique appelée la Rupture. Les routes extérieures sont devenues impraticables, les communications se sont effondrées et plusieurs Pokémon sauvages ont fui vers les zones habitées.

Les survivants se sont regroupés dans une métropole fortifiée bâtie à partir des infrastructures et quartiers des anciennes villes de Hoenn. Les huit champions ont accepté d'y maintenir les arènes comme centres de formation, de ravitaillement et de protection. La Ligue sert désormais de centre de commandement et de dernier rempart scientifique.

Le joueur arrive dans la ville avec une équipe déjà constituée. Le camion franchit le point de contrôle du secteur Transit ; une alarme de périmètre signale ensuite une brèche près de la zone d'étude de Birch. Le joueur doit aider à comprendre la Rupture et gagner la confiance des huit secteurs.

## Personnages et fonctions dramatiques

- **Le joueur** : nouvel arrivant avec une équipe complète, sans explication immédiate sur la façon dont il a traversé la zone interdite.
- **Roxanne** : archiviste du secteur minéral ; elle a découvert les premières traces de l'anomalie dans les sous-sols.
- **Brawly** : responsable des équipes de secours et des passages entre quartiers.
- **Wattson** : maintient le réseau électrique et les portes de la muraille.
- **Flannery** : protège les abris thermiques et les réserves d'énergie.
- **Norman** : coordonne la sécurité civile et doute de l'autorité de la Ligue.
- **Winona** : surveille les signaux et les mouvements au-dessus de la ville.
- **Tate et Liza** : étudient les perturbations psychiques observées chez les Pokémon.
- **Juan** : contrôle les réserves d'eau et l'accès aux installations souterraines.
- **Le Conseil des 4 et le Maître** : dirigent officiellement le dernier protocole de défense, dont le véritable objectif est dissimulé.

Les personnages et leurs identités d'origine sont conservés pour réutiliser les sprites, portraits et scripts existants. Les dialogues d'introduction et de défaite des huit champions ont été adaptés à leurs fonctions de responsables de secteurs ; leurs scripts de combat, récompenses de badges et événements de progression restent ceux de la décompilation d'origine.

## Progression proposée

1. **Arrivée — Le quartier du Transit**  
   Le joueur arrive dans une ville sous couvre-feu. Un centre Pokémon sert de point de ralliement. Une panne du bouclier extérieur déclenche un premier événement jouable. L'équipe du joueur est déjà complète.
2. **Enquête — Les archives de pierre**  
   Roxanne révèle que la Rupture ne vient pas d'une catastrophe naturelle. Le joueur récupère une première preuve dans une zone technique abandonnée.
3. **Réseau — Les secteurs en crise**  
   Brawly, Wattson et Flannery organisent les secours. Leurs arènes deviennent des étapes de stabilisation de trois infrastructures. Les combats débloquent des accès, pas seulement des badges.
4. **Dissensions — Le protocole de sécurité**  
   Norman découvre que les autorités ont caché des évacuations ratées. Winona apporte un relevé de signaux provenant de l'extérieur de la muraille.
5. **Origine — Les installations immergées**  
   Tate et Liza relient l'anomalie à une expérience conduite sous la ville. Juan ouvre les accès aux galeries hydrauliques. Un adversaire scénarisé tente de détruire les preuves.
6. **Les huit sceaux — Réactivation du rempart**  
   Les huit champions reconnaissent la légitimité du joueur. Les huit badges deviennent les autorisations nécessaires pour entrer dans le complexe de la Ligue.
7. **Ligue — Le dernier protocole**  
   Le Conseil des 4 teste la capacité du joueur à protéger la ville. Le Maître révèle que le bouclier est alimenté par l'anomalie et que sa stabilisation exige un choix.
8. **Conclusion — Après la Rupture**  
   Le joueur et les champions interrompent le protocole destructeur et stabilisent le cœur de l'installation. Une sortie vers l'extérieur redevient possible ; la ville choisit de ne pas abandonner les survivants. L'aventure se termine sur une ouverture maîtrisée, sans bloquer la sauvegarde post-Ligue.

## Carte et réemploi

Les cartes candidates à réunir en districts sont les anciennes zones de Rustboro, Dewford, Mauville, Lavaridge, Petalburg, Fortree, Mossdeep et Sootopolis. Les huit cartes de Gym existantes sont conservées comme intérieurs spécialisés, avec les dialogues des champions réécrits. L'introduction du camion et les dialogues de Littleroot présentent maintenant l'arrivée dans un abri d'urgence ; l'incident de Route 101 devient une brèche de périmètre. Les panneaux des huit secteurs et d'Ever Grande annoncent leurs fonctions d'urgence ; Rustboro et Devon Corporation introduisent le district des archives et les infrastructures de secours. Les installations de la Ligue à Ever Grande deviennent le complexe central.

Cartes utiles déjà repérées :
- Les huit cartes Gym, leurs leaders et leurs événements.
- Les centres Pokémon et boutiques existants.
- Le musée, Devon Corp, le ferry et les installations souterraines comme lieux d'enquête.
- Abandoned Ship, Seafloor Cavern et les autres zones ruinées comme zones facultatives ou secteurs interdits.

**Important :** ce document est un scénario et un plan de réemploi, pas la preuve que les cartes ont déjà été connectées. Les panneaux et dialogues donnent maintenant une identité aux secteurs, mais les connexions, warps, flags, objets et conditions de progression restent ceux de Hoenn et doivent être reconstruits puis validés ensemble. Les anciennes cartes de villes ne doivent pas être considérées comme une seule carte urbaine tant que leur graphe de déplacements n'a pas été vérifié.

## Règles de combat

- Niveau cible de tous les Pokémon de dresseurs : 50. Les 1 825 entrées standard de `trainer_parties.h` sont déjà normalisées à ce niveau ; les systèmes Frontier restent à vérifier.
- La difficulté vient des tailles d'équipe, des sets de capacités, des objets tenus et de l'IA.
- Les équipes de champions conservent une identité de type.
- Les combats scénarisés et les équipes secondaires (rematches, doubles, événements et modes spéciaux) doivent être recensés explicitement.
- Les combats de la Zone de Combat ne doivent pas être modifiés accidentellement sans décision de design, même si leurs données partagent des fichiers avec les dresseurs normaux.

## Décisions techniques à valider avant implémentation

- Le tirage de départ utilise désormais les 386 espèces standard de Kanto, Johto et Hoenn, en excluant `SPECIES_NONE`, `SPECIES_EGG` et les anciens placeholders Unown.
- Le générateur de départ utilise `CreateMon` et l'équipe est créée après le warp vers le camion ; compilation et test en jeu restent à effectuer.
- Le point d'insertion est après `WarpToTruck()` afin que la donnée de lieu de rencontre soit initialisée sur une carte valide.
- Préserver le format des sauvegardes ; les flags de progression existants seront réutilisés autant que possible.
- Construire une table de correspondance des niveaux de dresseurs avant toute modification en masse ; rechercher aussi les créations de Pokémon de script et les équipes non standard.
