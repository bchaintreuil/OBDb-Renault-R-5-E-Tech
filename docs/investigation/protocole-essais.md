# Protocole d'essais statiques et routiers

Véhicule de référence : Renault 5 E-Tech 2026, techno, 52 kWh. Outils : Pelican (PID Detector et sessions de scan), CarScanner en appoint, adaptateur vLinker (ELM327 v2.3).

But : faire varier une seule chose à la fois sur la voiture, relever ce que répondent les calculateurs, et en déduire la signification des identifiants encore inconnus. La cible principale est le superviseur `DA` (Bosch, 928 inconnus) et l'onduleur `DF` (Vitesco, 451 inconnus), puis le chargeur `DD`, le second calculateur thermique `98` et le freinage `2D`. C'est l'étape 4 de la méthode du [journal](journal.md), et elle sert les pistes P4, P7, P8, P9, P10 et P13.

Version du 16/12/2026. Rien n'a encore été essayé sur la voiture : les durées sont calculées à partir du scan du 16/12, à corriger après la répétition (phase 0).

## 1. Règles de sécurité

- Lecture seule. Les seules requêtes envoyées sont `22` (lecture d'un identifiant) et `3E 00` (présence). Aucune écriture, aucun effacement de défaut, aucune commande d'actionneur, aucune ouverture de session. Le terminal OBD de Pelican ne sert qu'à l'arrêt, pour des requêtes `22`.
- Aucune manipulation du téléphone en roulant. Soit un passager s'en occupe, soit tout est lancé à l'arrêt avant de partir et arrêté à l'arrêt après.
- Les manœuvres (accélération franche, lever de pied, freinage appuyé) se font sur route dégagée, sèche, sans personne derrière, dans les limites de vitesse. Un essai qui ne peut pas se faire proprement est reporté, il n'est pas forcé.
- Les aides à la conduite restent actives. Aucun essai ne demande de les couper.
- Les essais à l'arrêt se font frein de parking serré, sur un emplacement plat et hors circulation. La position N ne bloque pas les roues (manuel, « Commande de vitesses »).
- En charge, on ne touche ni au câble ni à la borne pendant un relevé. On arrête la charge par la voiture ou la borne avant de débrancher.
- L'adaptateur est retiré de la prise après chaque séance.
- Si un message d'alerte apparaît au tableau de bord pendant un relevé, on arrête le relevé, on retire l'adaptateur et on note le message et l'heure.

## 2. Ce que l'outil permet

Chiffres mesurés dans le journal brut du scan Pelican du 16/12/2026 (même adaptateur, même voiture).

| Situation | Débit mesuré |
|---|---|
| Balayage PID Detector, identifiant refusé | 45 ms par requête, soit environ 20 requêtes par seconde |
| Balayage PID Detector, réponse courte | 61 ms |
| Balayage PID Detector, réponse sur plusieurs trames | 90 ms |
| Suivi normal des paramètres (session de scan) | 75 à 110 ms par requête, soit environ 10 lectures par seconde |
| Changement de calculateur en cours de suivi | 0,25 à 0,4 s (3 à 6 commandes de réglage de l'adaptateur) |

Conséquences :

- Avec 10 lectures par seconde au total, suivre 20 identifiants donne une valeur toutes les 2 s pour chacun. En suivre 400 donne une valeur toutes les 45 s. On ne peut pas tout suivre vite.
- Il faut donc des états stables, tenus assez longtemps pour que chaque identifiant soit lu au moins deux fois. Les essais routiers sont construits en paliers pour cette raison.
- Regrouper les lectures par calculateur. Chaque aller-retour entre deux calculateurs coûte l'équivalent de 3 ou 4 lectures.
- Pelican ne tient pas la cadence demandée quand il y a trop de paramètres : il arbitre selon un poids (paramètre mis en avant 8, entrée de jauge 4, groupe de scan 2, simple affichage à l'écran 1, débogage 0,1). Un paramètre affiché sur une jauge est donc lu plus souvent qu'un paramètre seulement listé. Source : [Polling priorities](https://pelican.clutch.engineering/handbook/obd/polling-priorities).
- Le PID Detector prend la main sur l'adaptateur : pendant un balayage, le suivi normal est en pause. Les deux méthodes ci-dessous ne tournent pas en même temps.
- Une seule application à la fois sur l'adaptateur (Pelican ou CarScanner).

## 3. Deux méthodes de relevé

### M1. Instantané par plage (PID Detector)

On relance le PID Detector sur un seul calculateur et une plage d'identifiants réduite. Le résultat est une photographie de tous les identifiants de la plage à un instant donné. On compare ensuite les photographies de deux états.

- Avantages : aucun travail préalable, format de fichier déjà exploité (`.pidinvestigation`, journal `db.sqlite` horodaté), débit double du suivi normal, aucun identifiant oublié.
- Limites : un balayage couvre un calculateur et une plage à la fois, et il faut le relancer à la main. Sur route, il faut un passager.
- Usage : tous les essais statiques, la charge, et les paliers routiers s'il y a un passager.

Réglage : stratégie 29 bits, service `22` seul (le service `21` est refusé partout), recherche de calculateurs désactivée, calculateur et bornes de plage selon le tableau.

| Code | Calculateur | Plage | Requêtes | Durée estimée | Contenu |
|---|---|---|---|---|---|
| B1 | `DA` | `E100`-`E1FF` | 256 | 15 s | 118 DIDs, dont 12 qui bougent déjà à l'arrêt |
| B2 | `DA` | `0100`-`04FF` | 1024 | 1 min | 447 DIDs |
| B3 | `DA` | `3000`-`34FF` | 1280 | 1 min 10 | 327 DIDs |
| B4 | `DA` | `5000`-`50FF` | 256 | 15 s | 45 DIDs, charge et préconditionnement |
| B5 | `DF` | `7000`-`71FF` | 512 | 30 s | 138 DIDs, mesures de l'onduleur |
| B6 | `DF` | `E000`-`E1FF` | 512 | 30 s | 186 DIDs, dont les valeurs en virgule flottante |
| B7 | `DF` | `FD00`-`FDFF` | 256 | 15 s | 112 DIDs |
| B8 | `DD` | `3000`-`30FF` | 256 | 15 s | 27 DIDs, DC/DC |
| B9 | `DD` | `5000`-`50FF` | 256 | 15 s | 52 DIDs, chargeur |
| B10 | `98` | `3000`-`30FF` | 256 | 15 s | 37 DIDs, thermique |
| B11 | `2D` | `4A00`-`4DFF` | 1024 | 55 s | 174 DIDs, freinage |
| B12 | `DB` | `9000`-`92FF` | 768 | 50 s | 364 DIDs, BMS |

- Jeu complet : B1 à B12, environ 6 min de balayage, 10 min avec les réglages.
- Jeu réduit : B1, B2, B5, B6, environ 2 min 15. Pour les états brefs.
- Jeu charge : B4, B8, B9, B12, B1, environ 2 min.

Un seul fichier d'investigation par séance : chaque balayage s'y ajoute avec son heure de début et de fin. Noter sur la fiche l'ordre des balayages et l'état de la voiture pour chacun.

### M2. Suivi continu (session de scan)

Pelican lit en boucle une liste de paramètres pendant qu'on roule et enregistre la session. On obtient des courbes dans le temps, sans toucher au téléphone.

- Avantages : aucune manipulation en roulant, donc faisable seul. Donne l'évolution dans le temps.
- Limites : il faut d'abord déclarer les identifiants à suivre comme signaux provisoires (`UNK_...`) dans le `signalsets/v3/default.json` du fork. Pelican ne charge un fork que depuis sa branche par défaut (menu Parameters, Change source). Le débit plafonne à 10 lectures par seconde.
- Usage : accélérations, régénération, arrêts, trajet libre.

Deux cadences dans la liste :

- Lot de référence, cadence rapide (`freq` 0,25 à 1 s) : des signaux déjà compris, qui servent de repères.
- Lots de candidats, cadence lente : les inconnus à corréler, limités à ce qui a survécu au tri statique.

Durée d'un tour de liste, à calculer avant de partir : nombre d'identifiants x 0,1 s + nombre de calculateurs x 0,35 s. Un palier doit durer au moins deux tours.

CarScanner peut remplacer Pelican pour M2 : il accepte des PIDs personnalisés et enregistre en CSV. À réserver aux courtes listes (une vingtaine d'identifiants), la saisie se faisant à la main.

### Lot de référence

| Calculateur | Identifiant | Grandeur | Décodage | État |
|---|---|---|---|---|
| `DA` | `F449` | Pédale d'accélérateur | raw/2,55 % | Probable 4/5, lue 14,5 % pied levé |
| `DA` | `F40D` | Vitesse | raw km/h | Identifié |
| `DA` | `F461` | Couple demandé | raw - 125 % | Probable 4/5 |
| `DA` | `F4A4` | Rapport engagé | 4 octets | Probable 4/5 |
| `DB` | `9284` | Courant batterie | -(raw signé)/1000 A | Identifié, signe à confirmer |
| `DB` | `9005` | Tension batterie | raw/10 V | Identifié |
| `2D` | `4B04` | Vitesse véhicule | raw/100 km/h | Probable 4/5 |
| `2D` | `4B07` | Accélération longitudinale | (raw - 127) x 0,1 m/s² | Probable 4/5 |
| `2D` | `4B0E` | Pression de freinage | raw bar | Probable 4/5 |

Neuf lectures sur trois calculateurs : un tour en 2 s environ. Courant x tension donne la puissance électrique, repère principal pour trouver couple, régime et puissance moteur.

### Lots de candidats de départ

Avant tout tri statique, les meilleurs candidats sont les identifiants qui bougeaient déjà entre deux lectures voiture à l'arrêt.

| Lot | Calculateur | Identifiants | Nombre approché | Remarque |
|---|---|---|---|---|
| C1 | `DF` | `7038` à `703E`, `7046`, `7049`, `7054`, `7057`, `7087` à `7089` | 14 | Surtout des entiers signés de 4 octets qui oscillent autour de zéro : courants de phase, couple ou régime |
| C2 | `DF` | `702A`, `702D`, `702E`, `7034`, `7091`, `7092`, `7095` | 7 | 2 octets, dont deux tensions HT probables |
| C3 | `DF` | `E102` à `E10A`, `E11A` à `E11E`, `E134` à `E13B`, `E146` à `E14F`, `E185` à `E187`, `E193` | 35 | 4 octets en virgule flottante (voir plus bas) |
| C4 | `DF` | `E025` à `E03B`, `E116` à `E119`, `E151`, `E152`, `E162` à `E179` | 35 | 2 octets qui varient |
| C5 | `DF` | `FD17` à `FD1C`, `FD34`, `FD35`, `FD40`, `FD6A` à `FD70`, `FD8C`, `FD8D`, `FDA2`, `FDA6`, `FDF4`, `FDF6` | 19 | 2 octets qui varient |
| C6 | `DA` | `E11B`, `E13B`, `E13F`, `E140`, `E142`, `E144`, `E145`, `E17A`, `E17B`, `E17D`, `E185`, `E187` | 12 | Seuls DIDs `E1xx` du superviseur qui varient à l'arrêt |
| C7 | `DA` | `019D`, `019F`, `01EB`, `1153`, `30DC` | 5 | 2 octets qui varient |

Piste nouvelle, à vérifier : sur l'onduleur, les identifiants de 4 octets de la plage `E1xx` se lisent comme des nombres à virgule flottante IEEE 754. `E136` et `E137` donnent 356,6 V quand le BMS annonce 356,5 à 358,7 V, `E138` donne 29,3 et `E193` 27,8 (températures plausibles). Si cela se confirme, ces valeurs sont déjà en unités physiques et la moitié du travail est faite pour cette plage.

La liste M2 définitive se compose après la phase A : on retire ce qui n'a changé dans aucun état, on ajoute ce qui a changé.

## 4. Ce qu'il faut noter à côté

Les relevés OBD ne valent que par ce à quoi on les compare.

Pour chaque état statique, sur la fiche :

- heure à la seconde (celle du téléphone qui fait tourner Pelican) ;
- état de charge affiché, autonomie affichée, kilométrage ;
- température extérieure affichée ;
- état précis : branchée ou non, prête à rouler ou non, position du sélecteur, mode MULTI-SENSE, niveau de régénération, consommateurs allumés ;
- en charge : puissance et énergie affichées par la borne ou la voiture, temps restant annoncé.

Sur route, on ne note rien à la main. À la place :

- Filmer le tableau de bord en continu avec un second appareil fixé (vue classique avec le powermètre, vitesse, niveau de régénération, état de charge). La vidéo donne toutes les valeurs affichées, à la seconde.
- Enregistrer une trace GPS (vitesse et altitude) sur le second appareil.
- Annoncer à voix haute le début de chaque manœuvre (« palier 90 », « lever de pied niveau 2 »). La bande son de la vidéo sert de carnet.
- Synchronisation : au départ, à l'arrêt, filmer deux secondes l'horloge du téléphone Pelican, puis donner trois coups de pédale de frein espacés d'une seconde. Ils se retrouvent dans `2D` `4B0E`/`4B11` et sur la vidéo.

Fiche type, une ligne par état ou par manœuvre :

| N° | Heure | Essai | État de la voiture | SOC | Autonomie | km | T ext. | Balayages ou session | Remarques |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 10:02:15 | S3 | Débranchée, prête, N, Comfort, clim coupée | 58 % | 214 km | 5140 | 9 °C | B1 B2 B5 B6 | |

Les valeurs de cette ligne sont un exemple de remplissage, pas un relevé.

## 5. Phase 0 : répétition à l'arrêt (20 min)

À faire une fois, avant tout le reste. Elle valide l'outillage et recale les durées.

| N° | Action | Ce qu'on vérifie |
|---|---|---|
| T0.1 | Lancer le balayage B1 (`DA` `E100`-`E1FF`) et le chronométrer | Qu'un balayage restreint fonctionne et sa durée réelle |
| T0.2 | Lancer B5 à la suite dans la même investigation, exporter le fichier | Que plusieurs balayages s'enchaînent dans un fichier, et que l'export se relit |
| T0.3 | Au terminal, sur `DB` : envoyer `22 9005 9284` (deux identifiants dans une requête) | Si la lecture groupée est acceptée, le débit de M2 peut doubler ou tripler. Un refus (`7F 22 13` ou `7F 22 31`) est sans conséquence |
| T0.4 | Enregistrer une session de scan de 3 min avec les paramètres actuels du dépôt, puis l'exporter | Le format d'export d'une session de scan n'est pas documenté publiquement : il faut un exemple pour préparer l'analyse |
| T0.5 | Pendant T0.4, donner les trois coups de frein et filmer le tableau de bord | Que la synchronisation vidéo et données fonctionne |

Si T0.4 ne donne pas de fichier exploitable, les essais routiers se feront en M1 avec un passager, ou avec CarScanner et son export CSV.

## 6. Phase A : essais statiques

Méthode M1. Entre deux états, ne changer qu'une chose. Attendre 30 s après chaque changement avant de balayer. L'état S0 existe déjà : c'est le scan du 16/12 (branchée en AC, charge terminée à 60 %, à l'arrêt).

### A1. États d'alimentation

| N° | État | Balayages | Ce qu'on cherche |
|---|---|---|---|
| S1 | Débranchée, contact coupé, juste après ouverture de la porte | Découverte des calculateurs seule | Quels calculateurs répondent voiture non démarrée (P13) |
| S2 | Débranchée, contact mis sans être prête à rouler (bouton sans pédale de frein), si la voiture le permet | Jeu réduit | États de réveil, contacteurs HT ouverts |
| S3 | Débranchée, prête à rouler, N, frein de parking, tous consommateurs coupés | Jeu complet | L'état de base de tous les essais suivants. Comparé à S0, il isole tout ce qui dépend du branchement |
| S3 bis | Même état, 10 min plus tard | Jeu réduit | Ce qui dérive tout seul (compteurs, températures), à ne pas confondre avec un effet |

### A2. Commandes du conducteur, prête à rouler, frein de parking serré

| N° | Action | Balayages | Ce qu'on cherche |
|---|---|---|---|
| S4 | Sélecteur : N, puis D, puis R, puis B si la voiture l'a, pied sur le frein | B1, B2 à chaque position | Position du sélecteur, sens de marche, couple de rampage retenu |
| S5 | En N : pédale d'accélérateur à 0, environ 25, 50 et 100 %, tenue 20 s | B1 à chaque palier, B2 à 0 et 100 % | Position pédale brute, demande de couple. `F449` sert de repère |
| S6 | Pédale de frein : relâchée, appui léger, appui fort, tenus 20 s | B11 à chaque palier, B1 une fois | Pression, course de pédale, contacteur de feux stop |
| S7 | Volant : droit, un demi-tour à gauche, un demi-tour à droite | B11 | Angle volant (`0100`), sans intérêt pour ABRP, sert à valider `2D` |
| S8 | Mode MULTI-SENSE : Eco, Comfort, Sport, Perso, Smart si présent | B1, B2 à chaque mode | Mode de conduite, limite de puissance en Eco |
| S9 | Niveau de régénération aux palettes, en D pied sur le frein : roue libre, faible, moyen, maximal avec One Pedal | B1, B2, B5 à chaque niveau | Niveau de régénération demandé, état One Pedal |
| S10 | Frein de parking : serré, desserré (pied sur le frein, sur le plat) | B11 | États `4D11`, `4D12`, `4D1F` |

### A3. Consommateurs, prête à rouler, N

Un consommateur à la fois, 2 min de stabilisation, puis retour à l'état S3 avant le suivant. Le repère est la sortie du DC/DC (`DD` `3005` courant, `3006` puissance) et le courant batterie (`DB` `9284`).

| N° | Consommateur | Balayages | Ce qu'on cherche |
|---|---|---|---|
| S11 | Chauffage au maximum, ventilation forte | B10, B8, B1, B12 | Puissance de chauffage, rôle de `98` (P9), compresseur ou résistance |
| S12 | Climatisation au plus froid, ventilation forte | B10, B8, B1, B12 | Puissance du compresseur, pressions et températures du circuit |
| S13 | Paramètre « Eco » de la climatisation activé, même consigne que S11 ou S12 | B10, B1 | Bridage du confort thermique |
| S14 | Dégivrage de lunette arrière, puis dégivrage pare-brise | B8 | Charge 12 V, visible sur le DC/DC |
| S15 | Feux de croisement, puis feux de route, puis feux de détresse | B8, B11 | Charge 12 V, `2D` `4B14` |
| S16 | Sièges et volant chauffants si présents | B8 | Charge 12 V |

Les fonctions de carrosserie (feux, essuie-glaces, ouvrants) vivent sur le bus 11 bits (`745`, `74D`). Elles seront reprises quand le scan 11 bits sera exploité : les états S14 à S16 seront alors à rejouer avec ces calculateurs.

### A4. Charge en courant alternatif

Méthode M1, jeu charge. La limite de charge sert d'interrupteur : la relever de 60 à 80 % relance une charge.

| N° | État | Balayages | Ce qu'on cherche |
|---|---|---|---|
| S20 | Trappe ouverte, câble non branché | Jeu charge | État de la trappe |
| S21 | Câble branché, charge terminée ou limite atteinte (état S0) | Jeu charge | Point de comparaison le jour même |
| S22 | Limite relevée, charge en cours depuis 5 min, pleine puissance | Jeu charge, deux fois à 5 min d'écart | Courant et puissance AC, courant de charge, état « en charge », signe de `9284`, échelle de `900D` |
| S23 | Charge en cours, limite changée de 80 à 70 % | B4 | `DA` `502E` doit suivre la consigne |
| S24 | Charge différée programmée, câble branché, en attente | Jeu charge | État « en attente », heure programmée |
| S25 | Fin de charge, dans les 2 min qui suivent l'arrêt | Jeu charge | Bascule des états, nouvelle ligne dans l'historique `3063` à `3070` |
| S26 | Préconditionnement de l'habitacle lancé depuis l'application, voiture branchée | B10, B4, B8 | Chauffage sur secteur, `5003`/`5004` |

À noter à chaque balayage : puissance affichée, intensité réglée sur la borne ou le câble (monophasé ou triphasé), temps restant annoncé. Si possible, refaire S22 sur une borne triphasée 11 kW : les trois courants de phase du chargeur se distinguent alors.

### A5. Charge rapide en courant continu

Une seule séance suffit, de préférence de moins de 30 % à 80 %, pour traverser toute la courbe de puissance.

| N° | Moment | Balayages | Ce qu'on cherche |
|---|---|---|---|
| S30 | En route vers la borne, si un préconditionnement de la batterie est proposé par la navigation | Suivi M2 ou B12 à l'arrêt avant de brancher | Chauffage de la batterie, température d'entrée du liquide (`91CD`) |
| S31 | Branchée, avant le début de la charge | Découverte des calculateurs, puis jeu charge | Calculateurs présents en DC (P13), modem de charge |
| S32 | Toutes les 5 min pendant la charge | B12, B1, B4, B9 | Puissance de charge, limite de puissance admise (`9018`), températures, tension et courant demandés à la borne |
| S33 | Dans les 2 min après l'arrêt de la charge | Jeu charge | Bascule des états, historique |

À noter à chaque passage : puissance, tension et intensité affichées par la borne, état de charge affiché par la borne et par la voiture. Une photo de l'écran de la borne suffit, l'heure de la photo fait foi.

### A6. Facultatif

- V2L, si l'adaptateur est disponible : un appareil de puissance connue branché, jeu charge. Sens du courant inversé sur le chargeur.
- Voiture laissée une nuit dehors par temps froid, puis S3 : températures basses, limite de régénération réduite (le manuel annonce un freinage récupératif réduit batterie froide ou pleine).
- État S3 à 100 % de charge : limite de régénération à zéro ou presque (`DB` `900E`).

## 7. Phase B : essais routiers

Méthode M2 si la session de scan s'exporte (T0.4), sinon M1 avec un passager. Parcours conseillé : une portion plate et dégagée de voie rapide ou de départementale roulante, 5 km dans chaque sens, plus une côte régulière.

Avant de partir, à l'arrêt : état S3, synchronisation (trois coups de frein), démarrage de la vidéo, de la trace GPS et de la session. Mode Comfort, climatisation et chauffage coupés sauf mention contraire, pour que la puissance mesurée soit celle de la traction.

### B1. Paliers de vitesse

Régulateur de vitesse enclenché, vitesse tenue sans toucher aux pédales.

| N° | Palier | Durée | Ce qu'on cherche |
|---|---|---|---|
| R1 | 30, 50, 70, 90, 110 km/h, puis 130 si la route le permet | Deux tours de liste, 1 min au moins | Régime moteur (proportionnel à la vitesse), vitesse dans `DA` et `DF`, couple et puissance en régime établi |
| R2 | Les mêmes paliers dans l'autre sens | Idem | Élimine l'effet du vent et de la pente |

Le régime moteur doit être exactement proportionnel à la vitesse (rapport unique) : c'est l'identifiant le plus facile à trouver, et il valide toute la chaîne.

Le régulateur désactive les palettes de régénération (manuel) : relever le niveau de régénération avant de l'enclencher.

### B2. Accélérations

Chaque manœuvre trois fois, séparées par 20 s à vitesse stable.

| N° | Manœuvre | Ce qu'on cherche |
|---|---|---|
| R3 | 0 à 50 km/h, pédale à mi-course | Couple moteur, courants de phase, lien pédale et couple |
| R4 | 50 à 90 km/h, pédale à fond | Couple et puissance maximaux, à comparer à `DB` `900F` (puissance admise en décharge) |
| R5 | La manœuvre R4 en mode Eco, puis en mode Sport | Limitation de couple selon le mode |

### B3. Régénération et freinage

| N° | Manœuvre | Ce qu'on cherche |
|---|---|---|
| R6 | De 90 à 30 km/h pied levé, sans frein, pour chacun des quatre niveaux de régénération | Couple négatif, courant de recharge, signe de chaque grandeur, niveau de régénération |
| R7 | De 70 à 30 km/h, freinage léger et constant à la pédale | Part régénérative et part hydraulique : la pression (`4B0E`) doit rester faible |
| R8 | De 70 à 30 km/h, freinage appuyé | Bascule vers le freinage hydraulique |
| R9 | One Pedal activé : de 50 km/h jusqu'à l'arrêt complet, sans frein | Fin de régénération à basse vitesse, maintien à l'arrêt |

### B4. Arrêts et basses vitesses

| N° | Manœuvre | Ce qu'on cherche |
|---|---|---|
| R10 | Arrêt en D pied sur le frein 20 s, puis rampage frein relâché sur 20 m | Couple de rampage, vitesse très basse |
| R11 | Arrêt en côte, maintien, redémarrage | Aide au démarrage en côte, pente (`4D0A`) |
| R12 | Marche arrière sur 20 m, sur un parking | Signe de la vitesse et du régime, vitesses de roue signées |
| R13 | Un tour complet de rond-point à vitesse constante, dans chaque sens si possible | Écart entre roues gauches et droites, vitesse de lacet (`4B0C`, formule à refaire), accélération latérale |

### B5. Pente et trajet

| N° | Essai | Ce qu'on cherche |
|---|---|---|
| R14 | Côte régulière montée à 70 km/h, puis descendue à 70 km/h en régénération | Puissance positive et négative tenues longtemps, les plus faciles à corréler |
| R15 | Trajet libre de 20 à 30 km, ordinateur de bord remis à zéro au départ | Compteurs : énergie déchargée et régénérée (`9245`, `9247`), distance (`F817`), consommation moyenne, baisse de l'état de charge |
| R16 | 15 min d'autoroute, chauffage ou climatisation en marche | Températures moteur, onduleur et batterie qui montent, circuit de refroidissement, `98` |

Pour R15, noter au départ et à l'arrivée, à l'arrêt : kilométrage, état de charge, autonomie, puis à l'arrivée la distance et la consommation moyenne de l'ordinateur de bord.

## 8. Ordre conseillé

| Séance | Contenu | Durée | Méthode | Seul ? |
|---|---|---|---|---|
| 1 | Phase 0, puis S1 à S3 bis | 45 min | M1 | Oui |
| 2 | S4 à S16 | 1 h 30 | M1 | Oui |
| 3 | Charge AC, S20 à S26 | 1 h, étalée | M1 | Oui |
| 4 | Route : R1 à R13 | 1 h | M2, ou M1 avec passager | M2 oui, M1 non |
| 5 | Pente et trajet, R14 à R16 | 1 h | M2 | Oui |
| 6 | Charge DC, S30 à S33 | 40 min | M1 | Oui |

Les séances 1 et 2 passent avant la route : elles réduisent la liste des candidats, donc la durée d'un tour de liste en M2. La séance 3 peut se faire n'importe quand. Les séances 1 et 3 suffisent déjà à trier `DD` et une bonne part de `DA`.

Si le temps manque, l'essentiel tient en trois relevés : S3 (débranchée prête à rouler), S22 (charge AC en cours) et R1 (paliers de vitesse).

## 9. Fichiers à transmettre

Après chaque séance, déposer dans les fichiers du projet, pas dans le dépôt :

- le fichier `.pidinvestigation` (M1) ou l'export de la session de scan (M2) ;
- la fiche de relevé, en photo ou recopiée ;
- la vidéo du tableau de bord et la trace GPS pour les séances sur route ;
- les photos de la borne pour les charges.

Nom conseillé : `AAAA-MM-JJ_seanceN_methode`, par exemple `2026-12-20_seance2_M1`.

Les journaux Pelican contiennent le VIN (table `ZSESSION`) et certains identifiants renvoient des numéros de série : ces fichiers restent hors du dépôt public. Seuls les résultats dépouillés y entrent.

## 10. Dépouillement

- États statiques : tableau des identifiants dont la valeur change entre deux états, avec l'action qui les fait changer. Un identifiant qui ne change dans aucun état sort de la liste des candidats.
- Paliers : régression de chaque candidat contre la vitesse, la puissance électrique (courant x tension), l'accélération. Une corrélation forte donne à la fois la signification et l'échelle.
- Manœuvres : le signe (traction ou régénération, marche avant ou arrière) et le temps de réponse départagent les candidats restants.
- Charges : comparaison aux valeurs de la borne et à l'historique des charges du superviseur.

Un identifiant n'est proposé pour `signalsets/v3/default.json` que s'il a été vu dans au moins deux situations indépendantes et qu'il colle à une valeur affichée ou calculée. Les résultats iront dans `pids-29bits/` (statut et indice de certitude) et dans le journal.

## Méthode M3 : capteurs personnalisés de Car Scanner (19/12/2026)

Retenue le 19/12/2026, Pelican ne chargeant pas le signalset du fork (voir le [journal](journal.md)).

- Un fichier d'import (`.csp`, un tableau JSON) est généré depuis [signaux-provisoires.csv](signaux-provisoires.csv) : un capteur par DID, en-tête `DADAF1` (ou `DA2DF1` pour les repères du frein), commande `22` + DID, formule en valeur brute non signée sur 4 octets au plus, sans unité.
- Nom des capteurs : `ECU` + adresse du calculateur + DID (`ECUDA F449`), pour filtrer l'affichage sur un calculateur. Désactiver le profil de base de l'application : sinon ses quelque 150 capteurs sont lus à chaque cycle.
- Cadence : le champ `SkipCycles` du fichier vaut N - 1 pour la priorité 1/N de l'éditeur. Repères à chaque cycle, mesures sur 2 et 4 octets 1/4, octets seuls 1/10, tables 1/50, identification 1/100.
- Débit mesuré avec l'adaptateur du propriétaire : 14 à 22 lectures par seconde. Premier tour des 1 037 DIDs en 73 s, puis les repères toutes les 2,5 s environ.
- L'enregistrement s'exporte en CSV (`SECONDS`, `PID`, `VALUE`, `UNITS`), l'heure en secondes depuis minuit. Arrêter l'enregistrement avant de quitter l'application.
- Lecture seule : uniquement des requêtes `22`.
