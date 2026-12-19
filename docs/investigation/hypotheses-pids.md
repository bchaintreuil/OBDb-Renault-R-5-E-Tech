# Hypothèses et déductions sur les PIDs

Renault 5 E-Tech 2026, finition techno, batterie 52 kWh, moteur 110 kW.

Ce document consigne, pour les PIDs confrontés à la voiture, ce qui a été
**constaté** et ce qui est seulement **déduit ou supposé**. Il ne dépend
d'aucune application : il sert de référence au signalset, au tri par
calculateur ([pids-29bits/](pids-29bits/README.md)) et aux usages en aval
(par exemple [abrp.md](abrp.md)). À mettre à jour après chaque essai.

Statuts, identiques à ceux du tri par calculateur : **Identifié**, ou
**Probable** avec un indice de 1 à 5 (5 ou 4 : source concordante ou
recoupement ; 3 : la valeur égale une mesure connue au même moment ; 2 ou
1 : valeur seulement plausible).

État de la voiture pendant les relevés du 16/12/2026 : à l'arrêt, branchée
en AC, limite de charge de 60 % atteinte ; puis un court roulage et une
reprise de charge AC à environ 3 kW.

## BMS (`DB`)

| DID | Grandeur retenue | Formule | Statut | Constaté | Déduit ou supposé |
| --- | --- | --- | --- | --- | --- |
| `229002` | SOC utilisateur | u16 / 100, % | Identifié | 59,5 à 60,2 % alors que la charge venait de s'arrêter à la limite de 60 % ; le SOC réel du BMS lisait 63 à 64 % au même moment. | Correspondance avec l'affichage non vérifiée aux extrémités (0 et 100 %). |
| `2291C8` | Énergie disponible | u24, Wh | Identifié | 31,3 à 31,4 kWh à 60 %. | Énergie utilisable restante : 60 % de 52 kWh = 31,2 kWh. Même DID que la Zoe Ph2. |
| `229003` | État de santé (SOH) | u16 / 100, % | Probable 4 | 99,87 %. | Plausible à environ 5 000 km ; même DID que la Zoe. Aucune référence indépendante. |
| `229005` | Tension du pack | u16 / 10, V | Identifié | Environ 357 V, égale à la somme des cellules. | Le /100 du dépôt d'origine donnait 35,7 V : corrigé. |
| `229006` | Somme des tensions de cellules | u32 / 1024, V | Identifié | 357 V, soit 3,88 V par cellule sur 92 cellules ; égale à la somme des tensions lues cellule par cellule. | |
| `229284` | Courant du pack | s32 / 1000, A ; positif en charge à l'état brut | Identifié | Après inversion du signe : positif en traction, négatif au lever de pied (confirmé sur un trajet de 35 km, de -45 à +65 kW) ; environ 3 kW en charge AC une fois multiplié par la tension. | Échelle en mA non comparée à une référence à forte puissance. Signe en charge établi indirectement (puissance calculée par une application tierce), pas lu directement. |
| `229012` | Température moyenne du pack | u16 / 16 - 40, °C | Identifié | Égale à la moyenne tronquée des 12 sondes (`229131` à `22913C`). | |
| `229013`, `229014` | Température minimale, maximale | u16 / 16 - 40, °C | Probable 4 | 17 et 18 °C encadrent la moyenne de 17,6 °C. | Minimum et maximum des sondes d'après les noms Zoe ; non démontré, l'écart entre sondes étant trop faible pour trancher. |
| `22925F` | Odomètre vu par le BMS | u32 / 100, km | Identifié | 5 136,31 km, égal à l'odomètre du superviseur. | |
| `2291CF` | Kilométrage du pack | (u32 - 0x80000000) / 32, km | Probable 3 | Retard constant d'environ 103 km sur l'odomètre, sur quatre relevés appariés à l'historique des charges. | Décalage fixe et non facteur d'échelle. Cause inconnue ; hypothèse : kilomètres parcourus avant l'initialisation du compteur du pack. |
| `229243` | Énergie chargée cumulée | u32 / 1000, kWh | Identifié ; périmètre du comptage ouvert | 1 043,6 kWh, contre environ 900 kWh dans l'application du constructeur (écart de 14 %). Le superviseur lit 1 041 sur `DADA 223061` (valeur - 0x80000000). | Hypothèse : le BMS compte aussi l'énergie prise au réseau voiture branchée hors session de charge. À départager par un relevé avant et après une charge. |
| `229210`, `229215` | Nombre de charges complètes, partielles | compteurs | Probable 3 | 5 et 213, soit 218, contre 88 sessions dans l'application du constructeur. | Hypothèse : les recharges d'appoint voiture branchée sont comptées une à une. |
| Tensions de cellules | 96 emplacements | | Identifié | Les emplacements 93 à 96 lisent 0 V. | 92 cellules en série, conforme à l'architecture publiée (92s2p). Tension maximale du pack déduite : 386 V (4,20 V par cellule) à 391 V (4,25 V). Jamais mesurée à 100 %. |

Compteurs d'énergie cohérents entre eux : 1 266,7 kWh déchargés moins
331,8 kWh régénérés font 935 kWh nets, soit 18,6 kWh/100 km sur le
kilométrage parcouru.

## Superviseur (`DA`)

| DID | Grandeur retenue | Formule | Statut | Constaté | Déduit ou supposé |
| --- | --- | --- | --- | --- | --- |
| `22F4A6` | Odomètre | u32 / 10, km | Identifié | 5 136,3 km, égal à `DADB 22925F` et cohérent avec l'historique des charges. | Miroir du PID normalisé A6 (SAE J1979, non signé). |
| `22F40D` | Vitesse du véhicule | u8, km/h | Probable 4 | 0 à l'arrêt. | Miroir du PID normalisé 0D. Jamais lu en roulant. |
| `22F446` | Température extérieure | u8 - 40, °C | Probable 4 | 13 °C lus contre 12 °C au tableau de bord trois minutes plus tard ; 14 °C sur le scan. | Miroir du PID normalisé 46. Écart de 1 °C non expliqué (arrondi, filtrage ou sonde différente). |
| `223063` à `223070` | Historique des dernières charges | | Probable 3 | `22306E` donne les kilométrages 5 136, 5 091, 4 950, 4 842 km. | Structure des autres DIDs de la série à décoder. |

Hypothèse générale : les DIDs `F4xx` du superviseur reprennent les PIDs du
Mode 01 de même numéro, avec le même codage. Vérifiée sur `F4A6`, `F40D`
(valeur nulle seulement) et `F446`.

## Autres calculateurs

| ECU | DID | Hypothèse | Statut | Reste à faire |
| --- | --- | --- | --- | --- |
| `DF` onduleur | `22E136`, `22E137` | Tension HT en float32 IEEE 754 (356,6 V) ; plus largement, les DIDs de 4 octets en `E1xx` seraient des flottants. | Probable 3 | Vérifier en roulage. |
| `DD` chargeur | `225000` | Tension secteur, u16 / 10 V (230,5 V voiture branchée). | Probable 4 | Relever en charge active et débranché. |
| `DA`, `DF` | `22015A`, `22015B` | Temps absolu en minutes et en secondes, avec décalage 0xFF800000 et 0x80000000. | Probable 3 | |

Piège établi : `DA` et `DF` répondent à des numéros de DID connus sur la
Zoe Ph2, mais avec d'autres longueurs et d'autres valeurs. Les noms Zoe ne
se transposent que sur le BMS (`DB`, `DC`).

## Trajet du 17/12/2026

Résumé de trajet exporté par l'application de planification utilisée par le
propriétaire, alimentée par les DIDs ci-dessus (67 min, 35 km mesurés par
GPS). L'export ne contient pas de série temporelle.

- Odomètre `DADA 22F4A6` : 5 136 km au départ, 5 172 km à l'arrivée, soit
  36 km pour 35 km au GPS. La valeur de départ est celle lue la veille à
  l'arrêt (5 136,3 km). L'odomètre suit donc bien en roulant.
- SOC `DADB 229002` : 59,0 % au départ, 49,84 % à l'arrivée, soit 9,2 points,
  environ 4,8 kWh sur 52 kWh et 13,6 kWh/100 km. Ordre de grandeur plausible
  pour un trajet à 31 km/h de moyenne.
- La lecture alternée des deux calculateurs (`DB` puis `DA`) a tenu pendant
  tout le trajet.

Graphiques du même trajet dans l'application (lecture visuelle, sans
valeurs numériques exportées) :

- Puissance (tension `229006` x courant `229284`) : positive en traction,
  avec des pointes d'environ 65 kW, négative en décélération jusqu'à environ
  -45 kW, nulle à l'arrêt. Le signe du courant est donc confirmé en roulage
  sur toute la plage, et l'ordre de grandeur est cohérent avec un moteur de
  110 kW. L'échelle reste non comparée à une référence.
- Les phases de régénération n'ont pas été comptées comme une recharge
  (résumé : « sans recharge », 0 kWh ajouté).
- Température extérieure `22F446` : courbe en paliers de 1 °C, de 13 °C au
  départ à 9 ou 10 °C, avec des remontées à 11 et 12 °C. La valeur vit donc
  en roulant et ses paliers entiers correspondent au codage sur un octet.
  Pas de comparaison avec le tableau de bord sur ce trajet.
- SOC `229002` : descente régulière de 59,5 à 50 %, plus rapide sur les
  portions à plus de 100 km/h, avec de légères remontées en descente.
- Vitesse : courbe plausible (paliers vers 105 km/h), mais l'application ne
  dit pas si elle trace la vitesse du GPS ou `22F40D`. Ce DID reste donc
  non vérifié en roulant.

## Trajet et charge rapide du 19/12/2026 (superviseur `DA`)

Relevé Car Scanner de 31 min 30 : 7 min 30 à l'arrêt, 14 min de route
(pointe à 107 km/h, avec un court passage en marche arrière d'après le signe du régime moteur), puis une charge
rapide en courant continu d'environ 6 min 30 (55 à 78 A, 20 à 28 kW, de 55 à
60 %). Les 1 037 DIDs de la liste provisoire ont été lus en valeur brute
(méthode M3 du [protocole](protocole-essais.md)). Références : vitesse
`2D` `224B04`, pédale `22F449`, tension, courant et SOC lus au même moment
par le profil standard de l'application, et les relevés d'une application
de suivi de trajet (compteur, énergie avant et après la charge).

Bilan : 746 DIDs constants, 291 variables, dont 123 prennent plus de 5
valeurs. Parmi les variables, 83 ne bougent qu'en route, 79 en route et en
charge, 50 seulement en charge, 79 seulement aux transitions. Détail par
DID : [essais/2026-12-19-tri-da.csv](essais/2026-12-19-tri-da.csv). Un DID
constant sur ce relevé peut varier dans un état non essayé (charge AC,
autre mode de conduite).

Un seul relevé : aucun statut ne dépasse Probable 4. La corrélation est
calculée après interpolation de la référence aux instants de lecture.

| DID | Grandeur supposée | Formule supposée | Statut | Constaté |
| --- | --- | --- | --- | --- |
| `2D` `224B04` | Vitesse du véhicule | u16 / 100, km/h | Probable 4 | Intégrée sur le relevé : 8,13 km, contre 8,15 km au compteur de l'application de suivi. |
| `22F449` | Position de la pédale d'accélérateur | u8 / 2,55, % | Probable 4 | 37 au repos, soit 14,5 %, valeur identique au PID normalisé 49 lu au même moment ; 37 à 117 en route. |
| `22F0D0` | Odomètre | u16 ou plus, km entiers | Probable 4 | 5 209 puis 5 217, contre 5 209,03 et 5 217,19 km pour l'application de suivi. |
| `22017D` | Compteur de distance | pas de 10 m, grand décalage | Probable 3 | +812 sur le relevé, pour 8,13 km. |
| `22F817` | Distance, compteur partiel ? | u16 / 10, km | Probable 2 | 72,8 puis 80,9, soit +8,1 km. Origine du compteur inconnue. |
| `22F0D3` | Compteur de temps | minutes | Probable 3 | +1 par minute (204 245 au départ). |
| `22019D` | Régime du moteur électrique | u16 - 32768, tr/min | Probable 4 | r = 0,998 avec la vitesse ; 84,5 tr/min par km/h ; négatif en marche arrière. |
| `2230DC` | Régime du moteur électrique | s16, tr/min | Probable 4 | Même valeur que `22019D` sans le décalage (-430 à 8 840). |
| `2230C7`, `2230C8` | Régime de roue (ou d'arbre de sortie) | u16, tr/min | Probable 3 | r = 0,99 ; 833 à 103 km/h, soit 2,06 m par tour, la circonférence d'un pneu. Rapport avec le régime moteur : environ 10. |
| `2201F0`, `2230CE` | Vitesse | u16 / 100, km/h environ | Probable 3 | r = 0,99 ; pentes de 1/105 et 1/103, donc 3 à 5 % sous la vitesse du frein. Consigne, vitesse affichée ou autre source : non tranché. |
| `2211C8` | Vitesse | u16 / 10, km/h environ | Probable 3 | r = 0,99 ; 1 030 à 103 km/h. |
| `2201EB` | Pédale d'accélérateur, piste 1 | u16, mV ? | Probable 3 | r = 0,993 avec `22F449` ; 728 au repos, 2 301 au maximum atteint. |
| `2201EC` | Pédale d'accélérateur, piste 2 | u16, mV ? | Probable 3 | 356 à 1 079, la moitié de la piste 1, comme sur une pédale à deux pistes. |
| `22F44A` | Position de la pédale, capteur E | u8 / 2,55, % | Probable 3 | 37 à 152 ; miroir supposé du PID normalisé 4A. Lu rarement (75 points). |
| `2202C1` | Tension du pack | u16 / 10, V | Probable 3 | r = 0,92 avec la tension ; 3 399 à 3 676 pour 338 à 368 V. |
| `2202BE`, `2202BF` | Tension de cellule (minimum, maximum ?) | u16 / 100, V | Probable 3 | r = 0,99 et 0,92 ; 363 à 399 et 370 à 400, soit la tension du pack divisée par 92. |
| `221153`, `2201A1` | Suivent la tension du pack | inconnue | Probable 1 | r = 0,99 et 0,90 ; 4 380 à 4 831. Échelle non identifiée. |
| `22026F` | SOC | u16 x 100 / 65535, % | Probable 4 | r = 0,97 ; 54,8 à 60,3 %, comme le SOC normalisé. |
| `22F45B` | SOC | u8 / 2,55, % | Probable 4 | 140 à 154, soit 54,9 à 60,4 % ; miroir du PID normalisé 5B. |
| `2201B9` | SOC affiché | u8, % | Probable 4 | 55 avant la charge, 60 après, les deux valeurs lues par le propriétaire. Le tri initial le donnait pour une température : à corriger. |
| `223011` | SOC réel ? | u8 / 2, % | Probable 2 | 120 à 128, soit 60 à 64 %, au-dessus du SOC affiché comme le SOC réel du BMS. |
| `223048` | Puissance de charge | u8, kW | Probable 3 | 0 hors charge ; 19, puis 22, puis 26 pendant la charge (20 à 28 kW calculés côté batterie). |
| `223049` | Courant de charge | u8, A | Probable 3 | 0 hors charge ; 65 à 79 pendant la charge (55 à 78 A côté batterie). |
| `225023` | Courant de charge | (u16 - 20000) / 10, A | Probable 3 | 20 000 hors charge ; 71,4 à 80,2 A pendant la charge, comme `223049`. |
| `225029` | Consigne ou limite de courant de charge | u16 / 10, A | Probable 3 | 0 hors charge ; 210 au début, descend par paliers jusqu'à 60, puis remonte à 70. |
| `22502D` | Courant de charge mesuré | u16 / 10, A | Probable 3 | Suit `225029` à 1 A près. |
| `22502C`, `225028` | Propres à la charge | inconnue | Probable 1 | 508 à 586 ; 320 puis 82 à 96. |
| `2231D6` | Compteur lié à la charge | inconnue | Probable 1 | N'avance que pendant la charge. |
| `22015B`, `220430`, `2230DF`, `2230E2`, `22318A`, `22318B` | Compteurs de temps | secondes, décalage 0x80000000 | Probable 3 | Croissent comme le temps (r = 1,00) ; `22015B` avance d'une unité par seconde. |
| `22F461`, `22F4A4` | (couple demandé, rapport engagé) | | Non confirmé | Constants sur tout le relevé (125 et 0x01000000) : l'hypothèse du tri n'est pas vérifiée pour `F461`. |

Énergie de la charge : 2,48 kWh en intégrant tension x courant côté
batterie, contre +2,52 kWh d'énergie disponible et 2,9 kWh délivrés selon
l'application de suivi.

Rien sur le superviseur ne correspond à l'autonomie ni à l'énergie
disponible : cohérent avec la règle qui les lit sur le BMS.

## Second relevé du 19/12/2026 : actions annoncées (superviseur `DA`)

Relevé Car Scanner de 26 min avec la liste réduite (296 DIDs), 18,7 km dont
un tronçon d'autoroute (pointe à 118 km/h). Le propriétaire a annoncé
chaque action à la voix ; les annonces sont horodatées par leur heure de
réception. Recalage : les départs et arrêts annoncés précèdent de 34 à 42 s
les mêmes évènements dans l'enregistrement (vitesse du frein) ; un décalage
de 37 s est appliqué à toutes les annonces. Les DIDs d'état n'étaient lus
que toutes les 30 s : une action isolée est attribuée à 30 s près, et deux
actions rapprochées ne se distinguent pas.

Confirmations de grandeurs déjà proposées :

| DID | Grandeur | Formule | Statut | Constaté |
| --- | --- | --- | --- | --- |
| `22F40D` | Vitesse du véhicule | u8, km/h | Identifié | 486 points en roulant : pente 0,996 et r = 0,9999 face à `2D` `224B04` / 100 ; maximum 118. |
| `22F4A6` | Odomètre | u32 / 10, km | Identifié | 5 217,3 puis 5 235,9 km ; tableau de bord 5 217 puis 5 235 km. |
| `22F0D0` | Odomètre arrondi | km entiers | Probable 4 | 5 217 puis 5 236 : arrondi au plus proche, alors que le tableau de bord tronque. |
| `22F817` | Distance | u16 / 10, km | Probable 3 | +18,6 km, contre +18,7 km au compteur partiel du tableau de bord ; reprend à 81,0 km, valeur de fin du relevé précédent. Origine du compteur inconnue. |
| `22017D` | Compteur de distance | pas de 10 m | Probable 4 | +1 863, soit 18,63 km. |
| `2D` `224B04` | Vitesse | u16 / 100, km/h | Identifié | 18,7 km intégrés, égal au compteur partiel. |
| `2202C1` | Tension du pack | u16 / 10, V | Probable 4 | 3 584 quand le profil standard lit 358,4 V. |
| `2202BE`, `2202BF` | Tension de cellule minimale, maximale | u16 / 100, V | Probable 3 | 3,89 et 3,90 V pour 358,4 V sur 92 cellules (3,896 V). |
| `2201B9` | SOC affiché, arrondi | u8, % | Probable 4 | 60 puis 56 ; tableau de bord 60 puis 55 % (`22F45B` donne 55,7 %). |
| `223011` | SOC réel ? | u8 / 2, % | Probable 2 | 64 puis 59 %, par pas de 1 %. |
| `22F0D3` | Compteur de temps | minutes | Probable 4 | +1 toutes les 60 s, contact mis ou non. |
| `22F446` | Température extérieure | u8 - 40, °C | Probable 4 | 10 °C pendant tout le relevé (9 °C selon l'application de suivi une heure plus tôt). |

États reliés à une action annoncée :

| DID | État supposé | Valeurs | Statut | Constaté |
| --- | --- | --- | --- | --- |
| `22020D` | Position du sélecteur | 2 = R, 3 = N, 4 = D | Probable 3 | Change aux trois manœuvres annoncées (N vers R, R vers D, D vers N) et à aucun autre moment. P non essayé (pas de position P sur la voiture). |
| `22020F` | Position du sélecteur | 1 = R, 2 = N, 3 = D | Probable 3 | Mêmes instants que `22020D`. |
| `220215` | Marche arrière | 1 en R, 3 sinon | Probable 3 | Passe à 1 pendant la marche arrière seulement. |
| `22309B`, `22309C`, `225001` | Rapport engagé | 1, 0 et 1 000 en R ou D ; 0, 1 et 0 en N | Probable 3 | Basculent au passage de N à R et au retour de D à N. |
| `2201F3`, `22026A`, `22026B`, `220390`, `2203F5`, `2203F7` | Pédale de frein enfoncée | 1 (ou 4, 36 864, 2) pédale enfoncée | Probable 3 | À 1 aux quatre lectures faites pied sur le frein (avant le départ, freinage au péage, arrêt final), à 0 après chaque relâchement annoncé. À 1 aussi contact coupé. |
| `22E10B` | Freinage | 1 pendant un freinage | Probable 2 | Comme le groupe précédent, plus une forte décélération sans annonce. |
| `220295` | Pédale d'accélérateur relâchée | 1 = relâchée | Probable 3 | À 1 à l'arrêt et pendant les décélérations ; corrélation de -0,90 avec `22F449` au premier relevé. |
| `220296` | Frein de parking serré | 1 = serré | Probable 3 | À 1 du contact jusqu'au départ, à 0 en roulant, de nouveau à 1 après le serrage annoncé. `220330` porte le même état sur sa valeur 16. |
| `220401`, `223072`, `22E157` | Climatisation active (puissance allouée ?) | 40, 245 et 9 599 clim active ; 10, 25 et 999 clim coupée | Probable 3 | Basculent à la coupure annoncée de la clim puis à sa remise en route, et valent le niveau bas avant le contact. `22E157` vaudrait des watts (9,6 kW contre 1 kW) ; il était tombé à 2 000 pendant la charge rapide. |
| `22012C`, `2202D3`, `2201EF`, `220265`, `220338` | Contact mis | changent à la mise du contact | Probable 2 | `22012C` : 0 contact coupé, 1 contact mis, 3 après le premier rapport engagé. |
| `220193`, `2201BA`, `2201C2`, `220256` | Chaîne de traction active ? | 4, 1, 1 et 170 | Probable 2 | S'activent au premier rapport engagé et retombent 30 s après la coupure du contact. |
| `22308C`, `2210D4`, `2230BC`, `22E10D` | Seuil ou limite liés au roulage | 30 vers 80, 3 000 vers 8 000 | Probable 1 | Montent une demi-minute après le départ, redescendent juste avant l'arrêt final ; valent 10 et 1 000 contact coupé. |

Recherchés sans succès sur le superviseur : niveau de régénération
(quatre changements annoncés), maintien automatique à l'arrêt (auto hold),
ceinture, verrouillage des portes, feux de détresse. `22F461` et `22F4A4`
sont de nouveau constants. `223048` et `223049` restent à 0 hors charge,
comme attendu.

Bilan énergétique du relevé : 2,38 kWh nets côté batterie (dont 0,70 kWh
régénérés) pour 18,7 km, soit 12,7 kWh/100 km ; SOC affiché de 60 à 55 %.

## Essai à l'arrêt du 19/12/2026 : états du superviseur `DA`

Relevé Car Scanner à l'arrêt, 85 DIDs d'état lus toutes les 3,4 s, actions
annoncées à la voix. Recalage sur un repère (appui franc sur le frein) :
les annonces précèdent l'enregistrement de 25 s environ, écart retrouvé sur
toutes les actions suivantes à 3 s près.

| DID | État | Valeurs | Statut | Constaté |
| --- | --- | --- | --- | --- |
| `2201F3`, `22026B`, `22E10B` | Pédale de frein enfoncée | 0 relâchée, 1 enfoncée | Identifié | Les huit appuis et relâchements annoncés sont retrouvés un à un, plus l'appui nécessaire au desserrage du frein de parking. Second relevé cohérent. |
| `22026A`, `2203F5`, `2203F7`, `220390` | Pédale de frein enfoncée | 1 relâchée ; 4, 4, 2 et 36 864 enfoncée | Identifié | Mêmes instants. `22026A` passe brièvement par 2 et `220390` par 32 768 : états intermédiaires non interprétés. |
| `22020D` | Position du sélecteur | 2 = R, 3 = N, 4 = D | Identifié | Les quatre manœuvres annoncées (N-R, R-N, N-D, D-N) sont retrouvées, après les trois du second relevé. |
| `22020F` | Position du sélecteur | 1 = R, 2 = N, 3 = D | Identifié | Mêmes instants. |
| `220215`, `22E175` | Marche arrière sélectionnée | 1 et 8 192 en R ; 3 et 0 sinon | Identifié | En R seulement, sur les deux relevés. |
| `22309B`, `22309C`, `225001` | Rapport engagé (R ou D) | 1, 0, 1 000 engagé ; 0, 1, 0 en N | Identifié | Basculent aux quatre manœuvres. |
| `220296` | Frein de parking serré | 1 = serré | Identifié | Desserrage puis serrage manuels retrouvés ; second relevé cohérent (desserrage au départ, serrage à l'arrivée). |
| `220330` | Champ de bits | 16 = frein de parking serré, 2 = marche arrière | Probable 4 | 16, 18 en R, 0 frein de parking desserré. |
| `22012C` | État d'éveil | 0 en veille, 1 contact mis, 3 prêt à rouler | Probable 3 | Passe de 1 à 3 à la mise en route pied sur le frein. Au second relevé, le passage à 3 avait eu lieu au premier appui sur le frein suivi d'un rapport. |
| `220193`, `2201BA`, `220219`, `220256`, `220319`, `220349`, `2202C5` | Prêt à rouler | 0, puis 4, 1, 1, 170, 1, 2, 1 | Probable 3 | Basculent avec `22012C` à la mise en route et retombent après la coupure du contact (second relevé). |
| `22032F` | État combiné | 16 ou 17 repos, 21 frein enfoncé, 5 rapport engagé, 1 en roulant | Probable 2 | Suit à la fois le frein et le sélecteur. |

Non trouvés dans ces 85 DIDs : la coupure et la remise du maintien
automatique (auto hold) et les niveaux de régénération 1, 2 et 3. Limite de
la méthode : la liste réduite ne contient que les DIDs qui avaient varié au
premier relevé, pendant lequel ni la régénération, ni l'auto hold, ni le
mode de conduite n'avaient changé. Ces réglages peuvent donc se trouver
parmi les 746 DIDs écartés comme constants. À reprendre avec la liste
complète, par paliers d'une minute et demie (un tour complet prend 73 s).
Non essayés : modes de conduite, chauffage, coupure du contact.

## Rebalayage complet du 19/12/2026 : réglages de conduite (superviseur `DA`)

Relevé Car Scanner de 22 min (arrêt, trajet, arrêt) avec les 1 040 DIDs du
superviseur, actions annoncées à la voix. Cadence réelle : 19 DIDs toutes les
9 s, les autres DIDs courts toutes les 32 s environ. Les annonces précèdent
l'enregistrement de 30 s environ (appui sur le frein, frein de parking,
arrêt du véhicule). Sur ce relevé, 852 DIDs sont constants et 188 varient.

Méthode : pour chaque réglage, on cherche les DIDs stables sur chaque palier
annoncé et dont la valeur suit la séquence (par exemple 3, 2, 1, 3 pour la
régénération).

| Recherche | Résultat | Statut |
| --- | --- | --- |
| Niveau de régénération (3, 2, 1, puis 3, en roulant) | Aucun DID ne suit la séquence. 809 DIDs ont au moins une lecture sur chaque palier et sont écartés ; 231 n'ont pas été lus sur tous les paliers (paliers de 40 à 45 s pour un tour de 32 s), dont 226 constants sur tout le relevé. | Non trouvé sur `DA` |
| Auto hold coupé puis remis (en roulant) | Aucun DID d'état ne suit la séquence (seuls `22E17D` et `22E17E`, qui oscillent en permanence, y répondent par hasard). Même couverture. | Non trouvé sur `DA` |
| Climatisation coupée puis remise | `220401` (40 / 10), `223072` (245 / 25) et `22E157` (9 599 / 999) confirmés ; nouveaux : `220186` et `22018F` (6 active, 1 coupée ; `22018F` repasse par 2). | Probable |
| Mise du contact (voiture déjà éveillée) | `22E16A` passe de 0 à 1 et revient à 0 à la coupure du contact. Changent aussi une seule fois à cet instant : `220106` (7 à 0), `2201E8` (0 à 1), `2231A7` (0 à 1), `22E10F` (18 à 16), `22E138` (6 à 5), `22033E` (1 à 0). | `22E16A` probable, les autres hypothèses |
| Feux de détresse coupés | `2202D2` passe de 1 à 0 à l'instant annoncé et ne change plus. Une seule transition observée. | Hypothèse |
| Véhicule immobile | `22E14D` et `22E150` valent 1 à l'arrêt et 0 en roulant (deux transitions). | Hypothèse |

Corrections apportées par ce relevé :

- `22012C` valait déjà 1 voiture éveillée sans contact, et ne change pas à la
  mise du contact : 1 signifie « éveillé », pas « contact mis ». Il passe à 3
  en même temps que le sélecteur passe en D (prêt à rouler).
- `220116` enchaîne 1, 0, 4, 8, 12, 8, 26 au fil du démarrage puis 12 et 0 à
  l'arrêt : état de la chaîne de traction, non interprété.

Non essayés : One Pedal, modes de conduite, chauffage au maximum. Le niveau
de régénération et l'auto hold sont probablement portés par un autre
calculateur (frein `2D` pour l'auto hold) ; à défaut, un essai à l'arrêt en D
avec des paliers de 1 min 30 lèverait le doute sur les 231 DIDs non couverts.

## Relevé de validation du 19/12/2026 : capteurs nommés du superviseur `DA`

Relevé Car Scanner de 30 min (attente, trajet de 8,1 km, arrivée, début de
charge en courant alternatif) limité aux 91 capteurs auxquels une fonction a
été attribuée, lus toutes les 4 s et convertis en unité réelle. Références :
vitesse du calculateur de frein (`2D 4B04`), PIDs normalisés du Mode 01 lus
en parallèle, annonces vocales de la fin du trajet (en avance de 39 s).

| DID | Fonction | Constat sur ce relevé | Statut |
| --- | --- | --- | --- |
| `22F40D`, `2201F0`, `2230CE`, `2211C8` | Vitesse en km/h (brut, /100, /100, /10) | Pentes de 0,996 à 1,006 face à `2D 4B04`, r de 0,998 à 0,999. | Confirmé |
| `22F4A6`, `22F817`, `22F0D0`, `22017D` | Kilométrage (/10), distance (/10), km entiers, pas de 10 m | +8,1 km, +8,1 km, +8 km, +816 pas pour 8,2 km intégrés sur la vitesse. | Confirmé |
| `22019D`, `2230DC` | Régime moteur en tr/min (décalé de 32 768 ; signé 16 bits) | 84,1 et 84,3 tr/min par km/h, les deux se superposent. | Confirmé |
| `2230C7`, `2230C8` | Régime de roue en tr/min | 8,19 tr/min par km/h, soit 2,03 m par tour. | Confirmé |
| `2202C1` | Tension du pack (/10) | Écart moyen de 0,5 V avec le PID normalisé de tension. | Confirmé |
| `2202BE`, `2202BF` | Tension de cellule minimale et maximale (/100) | À 0,005 V près de la tension du pack divisée par 92. | Confirmé |
| `22F45B`, `22026F`, `2201B9` | État de charge en % | Écart moyen de 0,4 à 0,6 point avec le PID normalisé ; `2201B9` descend de 49 à 45 par pas entiers. | Confirmé |
| `22F449`, `22F44A` | Pédale d'accélérateur en % (/2,55) | Suivent le PID normalisé de position de pédale (pente 0,99). | Confirmé |
| `2201EB`, `2201EC` | Pistes 1 et 2 de la pédale | La piste 2 vaut la moitié de la piste 1 (pente 0,496, r 0,9996). | Confirmé |
| Compteurs `22015B`, `220430`, `2230DF`, `2230E2`, `22318A`, `22318B`, `22F0D3` | Temps en secondes, et en minutes pour `22F0D3` | +1 par seconde ; +30 en 29,5 min. | Confirmé |
| `22E16A`, `2201E8`, `2231A7`, `2202C5` | Contact mis (1) | Passent à 1 puis à 0 aux deux instants du contact, comme au relevé précédent. `2202C5` était classé à tort « prêt à rouler ». | Confirmé |
| `220106`, `22033E` | Contact coupé (7 et 1) | Inverses des précédents, mêmes instants. | Confirmé |
| `22012C`, `220193`, `2201BA`, `220219`, `220256`, `220319`, `220349` | Prêt à rouler | Basculent ensemble 2 min 40 après le contact, sélecteur encore en N : l'état ne dépend pas de la position D. En charge, `220256` vaut 85 et `220319` vaut 1. | Confirmé |
| `220296`, `220330` | Frein de parking serré | Desserrage au départ, serrage retrouvé à l'instant annoncé. | Confirmé |
| `22020D`, `22020F`, `22309B`, `22309C`, `225001` | Sélecteur et rapport engagé | N vers D au départ, D vers N à l'instant annoncé. | Confirmé |
| Pédale de frein (`2201F3` et les six autres) | Enfoncée ou non | Les sept capteurs s'accordent entre eux à plus de 96 %. | Confirmé |
| `223048` | Puissance de charge en kW | 3 en charge alternative, pour 3,1 kW au PID normalisé. | Confirmé (alternatif et continu) |
| `223049`, `225023`, `225029`, `225028` | Courants et consigne de charge | Restent à 0 en charge alternative : propres à la charge rapide en courant continu. | Précisé |
| `22502D` | Courant de charge (/10) | 7,1 en charge alternative alors que la batterie reçoit 9,1 A : grandeur non comprise. | Hypothèse |
| `223011` | État de charge « réel » (/2) | 5 points au-dessus de l'état de charge normalisé (53 à 50 contre 48,6 à 45,1). | Hypothèse |
| `22E14D`, `22E150` | Véhicule immobile | Accord de 85 % seulement avec la vitesse nulle. | Écarté sous cette forme |
| `22E10F`, `22E138` | Liés au contact | Reviennent à leur valeur de repos 30 s après la coupure du contact. | Hypothèse |
| `2202D2` | Feux de détresse allumés (1) | Une impulsion de 3 s avant le départ : le propriétaire confirme avoir activé les feux de détresse à cet instant. Avec l'extinction du relevé précédent, deux occurrences concordantes. | Probable |
| `220401`, `223072`, `22E157` face à `220186`, `22018F` | Climatisation | Les trois premiers suivent le contact et s'interrompent, les deux autres restent à 6 : peut-être fonctionnement effectif contre demande. Aucune action annoncée. | Hypothèse |

La formule signée `SIGNED(A)*256+B` fonctionne dans Car Scanner (`2230DC`).
Non exercés sur ce relevé : marche arrière, température extérieure comparée
au tableau de bord (11 puis 10 °C lus).

## Charge en courant alternatif du 19/12/2026 (superviseur `DA`)

Relevé Car Scanner de 30 min pendant une charge à domicile (3,1 kW, 9,1 A
côté batterie, contact coupé, aucune action), avec la liste complète : 1 037
DIDs lus de 7 à 16 fois chacun. Comparaison avec la charge rapide en courant
continu du même jour et avec les relevés hors charge. 135 DIDs prennent une
valeur jamais vue hors charge ; les plus lisibles :

| DID | Hors charge | Charge alternative | Charge rapide | Lecture proposée | Statut |
| --- | --- | --- | --- | --- | --- |
| `22304B`, `223050`, `223058`, `223076`, `223083`, `223089`, `22E177` | 0 | 1 | 1 | Charge en cours | Probable |
| `2230A2`, `223056`, `22E141`, `22E149`, `223075` | 0 | 3, 5, 20 000, 10 000, 43 689 | identiques | Liés à la charge, quel que soit le type | Hypothèse |
| `220116` | 0 à 28 | 257 | 256 ou 257 | État de la chaîne de traction : 257 = en charge | Probable |
| `22305A` | 0 | 1 | 2 | Type de charge : 1 alternatif, 2 continu | Probable |
| `223185` | 0 ou 4 | 2 | 1 | Type de charge, codage inverse | Hypothèse |
| `220256` | 0 ou 170 | 85 | 43 | État combiné (170 prêt à rouler, 85 et 43 en charge) | Hypothèse |
| `223048` | 0 | 3 | 18 à 26 | Puissance de charge en kW | Confirmé |
| `22304E` | 0 | 219 | 0 | Tension du secteur en V | Hypothèse |
| `223052`, `223053`, `223055`, `2230A3` | 0 | 15, 3, 26, 4 | 0, 0, 5, 0 | Grandeurs du côté alternatif (courant disponible ?) | Hypothèse |
| `22502C`, `22502D` | 0 | 70 | 470 à 530, environ 600 | Suivent le niveau de courant, échelle non comprise | Hypothèse |
| `22E187` | 0 ou 10 000 | 2 670 | 531 | Non interprété | Hypothèse |
| `22032D`, `22032E`, `2203E2`, `2203E3`, `2203E4`, `2203E7`, `2203FA`, `220408`, `223087` | 0 | 4, 8, puis 1 | 0 | Propres à la charge alternative, ou à l'état contact coupé | Hypothèse |
| `22012F`, `220265`, `22308B` | 4, 1, 15 | 0 | 4, 1, 15 | Idem, sens inverse | Hypothèse |

Réserve : la charge alternative s'est faite contact coupé (`22012C` = 0),
la charge rapide voiture éveillée (`22012C` = 1). Les deux dernières lignes
peuvent donc tenir au contact coupé plutôt qu'au type de charge ; il faut un
relevé contact coupé sans charge, ou un arrêt de charge annoncé, pour trancher.

## Charge en courant alternatif du 19/12/2026 (chargeur `DD`)

Premier suivi en direct du chargeur : relevé Car Scanner de 10 min, 131 DIDs,
un tour toutes les 4 s. Séquence annoncée : charge en cours (3,4 kW au
tableau de bord, prise de 16 A), arrêt de la charge, débranchement, trappe
refermée puis rouverte, rebranchement, reprise de la charge. Les annonces
précèdent l'enregistrement de 15 à 25 s. 80 DIDs sont constants, 51 varient.

| DID | Lecture | En charge | Charge arrêtée ou débranché | Statut |
| --- | --- | --- | --- | --- |
| `225000`, `225002` | Tension du secteur, /10 V | 222,0 V | 0,7 V, même câble branché sans charge | Confirmé |
| `225024` | Fréquence du secteur, /10 Hz | 50,0 | 0 | Confirmé |
| `223002`, `223032`, `225008`, `225036` | Tension haute tension, /10 V | 345 V | 344 V | Confirmé (344,3 à 345,4 V au PID normalisé) |
| `223004` | Tension du réseau 14 V, /1000 V | 15,00 V | 13,45 V | Confirmé (14,9 puis 13,4 V mesurés par l'adaptateur) |
| `223010`, `223023` | Autres mesures du réseau 14 V, /1000 V | 14,89 et 14,66 V | 13,38 et 13,17 V | Probable |
| `223005` | Courant de sortie du convertisseur 14 V, /10 A | 34 puis 17 A | 19 A | Probable |
| `225032` | Courant maximal autorisé, /10 A | 16,0 A | 0 débranché ; 16,7 A câble branché sans charge | Probable (prise de 16 A ; 3 550 W sous 222 V = 16,0 A) |
| `225009` | Courant de sortie haute tension du chargeur, /100 A | 9,75 A | 0,04 A | Probable (la batterie reçoit 8,8 à 9,2 A) |
| `225011` | Puissance, (brut - 30 000) W | 3 550 W | 0 | Probable (3,4 kW au tableau de bord) |
| `225005`, `225006`, `225003`, `225004`, `225010`, `22500A` | Suivent la charge | 796 et 802 au-dessus de 32 768 ; 56 ; 75 ; 7 100 ; 7 530 | 0 ou proche | Hypothèse, échelle inconnue |
| `225001` | État du chargeur | 131 | 133 arrêté ou débranché, 134 branché en attente, 132 en transition | Probable |
| `225015`, `225020` | Charge en cours | 1 | 0 | Probable |
| `225030`, `22500B`, `225029`, `223020`, `223021`, `223015` | États liés à la charge | 1 ; 5 ; 2 206 ; 132 ; 133 ; 250 | 4 ; 3 ; 2 046 ; 52 ; 116 ; 270 | Hypothèse |
| `223007`, `223030`, `223033`, `223034` | Réinitialisation au branchement | 6, 3, 1, 1 | Passent par 11 puis 1, et par 0, pendant 13 s au rebranchement | Hypothèse |

Corrections : `223006` reste à 3 650 quelle que soit la charge du convertisseur,
ce n'est donc pas sa puissance de sortie. Aucun DID du chargeur ne réagit à
la trappe de charge. `225025` (230) et `225017` (500) sont constants :
valeurs nominales plutôt que mesures.

## Règles retenues

- Une formule reflète la signification de la valeur : signé seulement pour
  les grandeurs signées (courant), non signé pour un odomètre, une tension
  ou un cumul, même quand le résultat serait identique.
- Source d'une grandeur : la batterie se lit sur le BMS (`DB`), les
  grandeurs générales du véhicule (kilométrage, vitesse, température
  extérieure) sur le superviseur (`DA`).
- Une contrainte d'outil ne justifie un écart à la définition normalisée que
  si elle a été constatée, et se présente alors comme un contournement.

## Questions ouvertes

1. `22F40D` et `22F446` en roulant (compteur, tableau de bord).
2. Tension du pack à 100 %, pour fixer la tension maximale par cellule.
3. `229243`, `229210`, `229215` avant et après une charge.
4. Origine du retard de 103 km de `2291CF`.
5. Courant `229284` en charge rapide et à forte puissance.
6. Nommer les états du superviseur (79 DIDs ne changent qu'aux transitions) par un essai à l'arrêt, une action à la fois ; refaire le relevé en charge AC.
7. DID d'état (charge en cours, prise branchée, position du sélecteur) :
   aucun identifié ; à chercher par un scan de `DA` et `DD` en charge active.
8. Relevés manquants : voiture débranchée, et en charge active.
